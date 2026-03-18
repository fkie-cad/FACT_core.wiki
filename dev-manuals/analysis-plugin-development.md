# Analysis Plugin Development

0. [Introduction](#0-Introduction)
  - 0.1. [`./install.py`](#installpy) 
  - 0.2. [`./view/PLUGIN_NAME.html`](#viewplugin_namehtml) 
1. [Writing general analysis plugins](#1-writing-general-analysis-plugins)
  - 1.1. [`./code/PLUGIN_NAME.py`](#codeplugin_namepy)
  - 1.2. [The schema](#the-schema)
  - 1.3. [The `__init__` method](#the-__init__-method)
  - 1.4. [The `__analyze__` method](#the-analyze-method)
  - 1.5. [The `summarize` method](#the-summarize-method)
  - 1.6. [Configuration](#configuration)
  - 1.7. [The internal folder](#the-internal-folder)
  - 1.8. [Writing tests](#writing-tests)
2. [Writing yara-based analysis plugins](#2-Writing-yara-based-analysis-plugins)

## 0. Introduction

FACT Analysis plugins can work on the contents of a file or on results of other analysis plugins.
Analysis in FACT is file-based: In general, a plugin is executed on each file which is (recursively) extracted from the
uploaded firmware container and the container itself.
This allows to run the same set of analyses on each firmware layer.
Results of each layer can be propagated by adding a summary to the plugin, thus making partial results on individual
files visible at the firmware level.
The ability to use results of other plugins, additionally allows to create incremental analysis workflows.
An example for this is the cve_lookup plugin which uses the results of the software_components plugin to check software
versions that were found against the CVE database.

FACT detects plugins automatically during startup as long as they are stored in *src/plugins/analysis/*.
A plugin consists of folders and files following the following template:

```
.
├── __init__.py
├── install.py [OPTIONAL]
├── apt-pkgs-runtime.txt [OPTIONAL]
├── apt-pkgs-build.txt [OPTIONAL]
├── code
│   ├── __init__.py
│   └── PLUGIN_NAME.py
├── docker [OPTIONAL]
│   └── Dockerfile
├── internal [OPTIONAL]
│   └── ADDITIONAL_SOURCES_OR_CODE
├── requirements.txt [OPTIONAL]
├── routes [OPTIONAL]
├── signatures [YARA PLUGINS ONLY]
├── test [OPTIONAL]
│   ├── __init__.py
│   ├── test_PLUGIN_NAME.py
│   └── data
│       └── SOME DATA FILES TO TEST
└── view
    └── PLUGIN_NAME.html [OPTIONAL]
```

Only the files `__init__.py`, `code/__init__.py` and `code/PLUGIN_NAME.py` are mandatory for the plugin to work.
Let's have a quick look at the other files:

### `./install.py`

`install.py` when provided is run automatically during the installation of FACT, but can also be executed on its own.

Put your dependencies in the `apt-pkgs-{build,runtime}.txt` files for debian packages needed for building/installing
your plugin.
Put your Python package dependencies (from [PyPI](https://pypi.org/)) in `requirements.txt`.

A basic install.py should look like this:

```python
#!/usr/bin/env python3

import logging
from pathlib import Path

try:
    from plugins.installer import AbstractPluginInstaller
except ImportError:
    import sys

    SRC_PATH = Path(__file__).absolute().parent.parent.parent.parent
    sys.path.append(str(SRC_PATH))

    from plugins.installer import AbstractPluginInstaller


class YourInstaller(AbstractPluginInstaller):
    base_path = Path(__file__).resolve().parent
    # Insert your code here by overwriting functions of AbstractPluginInstaller


# Alias for generic use
Installer = YourInstaller

if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    Installer().install()
```

Most of this is boilerplate code that allows the file to be run individually.
The class `AbstractPluginInstaller` contains the actual installation logic.
It automatically handles installation of Python and apt packages provided in the files mentioned above (if present).
Other kinds of installation code should be placed in the appropriate method:

- `install_other_packages` for installing packages other than Python or deb
- `install_files` for installing/downloading files
- `build` for installing projects and compiling source files
- `install_docker_images` for compiling a docker image (the method `_build_docker_image` may come in handy here)

### `./view/PLUGIN_NAME.html`

This optional file can contain a customized view utilizing [Jinja2](https://jinja.palletsprojects.com/en/stable/)
template features.
If there is no custom template, a simple default template is used to show the results of an analysis.
This standard template just generates a table from the key-value pairs in the result dictionary including all entries.

> [!CAUTION] 
> Due to the internal FACT processing, this directory should not contain more than one file.
> That means you cannot add dependencies, like .js or .css files to your view.

---

> [!TIP]
> To get started, you can copy the `example_plugin` from the folder `src/plugins/analysis` to start
> your own development.

## 1. Writing general analysis plugins

Plugins may implement completely genuine analysis techniques, use available python libraries or merely wrap existing
tools in script or binary form.

### `./code/PLUGIN_NAME.py`

This file contains the actual plugin code.
Let's take a look the `example_plugin`:

```python
import io
from pathlib import Path

from pydantic import BaseModel, Field
from semver import Version

from analysis.plugin.plugin import AnalysisFailedError, AnalysisPluginV0


class AnalysisPlugin(AnalysisPluginV0):
    class Schema(BaseModel):
        number: int = Field(description='This is a description of the field number.')
        name: str
        first_byte: str
        virtual_file_path: dict
        dependant_analysis: dict

    def __init__(self):
        super().__init__(
            metadata=self.MetaData(
                # mandatory fields:
                name='ExamplePlugin',
                description='An example description',
                version=Version(0, 0, 0),
                Schema=self.Schema,
                # optional fields:
                system_version=None,
                mime_blacklist=[],
                mime_whitelist=[],
                dependencies=['file_type'],
                timeout=5,
            )
        )

    def summarize(self, result):
        return ['big-file', 'binary']

    def analyze(self, file_handle: io.FileIO, virtual_file_path: dict, analyses: dict) -> Schema:
        first_byte = file_handle.read(1)
        if first_byte == b'\xff':
            raise AnalysisFailedError('reason for fail')
        if first_byte == b'\xee':
            raise Exception('Unexpected exception occurred.')
        return AnalysisPlugin.Schema(
            number=42,
            name=Path(file_handle.name).name,
            first_byte=first_byte.hex(),
            virtual_file_path=virtual_file_path,
            dependant_analysis=analyses['file_type'].model_dump(),
        )
```

An analysis plugin always contains a plugin class which inherits from `AnalysisPluginV0`.
This class may contain five important parts:

- the schema (mandatory),
- the `__init__` method (mandatory),
- the `analyze` method (mandatory),
- the `summarize` method (optional),
- and the `get_tags` method (optional).

### The schema

The schema is used to define the structure of the analysis result.
Knowing the structure is important for working with the results and writing database queries.
The schema inherits from [pydantic's BaseModel class](https://docs.pydantic.dev/latest/api/base_model/).
It contains fields of the result, their type and optionally a default value.
You can also use nested models to annotate the structure of more complex results.
In addition to this, it is possible to set a description for each field by using the [
`Field` class](https://docs.pydantic.dev/latest/api/fields/).

A schema could look like this:

```python
class Schema(BaseModel):
    mandatory_value: str
    mandatory_value_with_description: list[str] = Field(description='Some description.')
    optional_value: int = 42
    optional_value_with_description: str = Field(description='Some description.', default='foo')
```

### The `__init__` method

The `__init__` method is used for setting metadata and configuring the plugin.
The call to `super().__init__` is mandatory and contains an instance `MetaData`.
Here, the name of the plugin, the version, the description and the schema (discussed above) are set.
Optionally, you can also specify the following:

- a `system_version` (e.g. the version of a tool or docker image your analysis relies on)
- a `mime_blacklist` or `mime_whitelist`
    - a `mime_blacklist` will cause the plugin to only run on files whose MIME type differs from the ones provided here
    - a `mime_whitelist` will cause the plugin to only run on files whose MIME type matches one of the ones provided
      here
    - blacklisting can be useful for optimizing your plugin's performance (by skipping file types on which analysis does
      not make sense)
        - e.g. compressed file types like ZIP archives will not produce results for most analysis plugins
        - another examples: the `elf_analysis` plugin only works on ELF files, so it uses a whitelist
    - since providing both a whitelist and a blacklist makes no sense, this will cause an error
- `dependencies` may list the names of other plugins whose results will be passed to the `analyze` method as part of
  the `analyses` dictionary
    - these plugins will also be scheduled when selecting this plugin during upload
- `timeout` allows setting a timeout for this analysis plugin
    - if no timeout is set, the default value of five minutes is used
    - if the timeout is reached, the analysis will be canceled and no result will be stored in the database (so make
      sure
      that it is sufficient for your use case)

### The `analyze` method

The `analyze` is where the actual analysis logic goes, that is executed when the plugin analyzes a file.
The structure looks like this:

```python
def analyze(self, file_handle: io.FileIO, virtual_file_path: dict, analyses: dict[str, pydantic.BaseModel]) -> Schema:
    ...
    return self.Schema(
        field1=...,
        field2=...,
        ...
    )
```

The `file_handle` represents the input file that is analyzed by the plugin.
It supports the methods `read` and `seek` like a file pointer.
You can also retrieve the (full) file path with `file_handle.name` which is needed for calling external tools.

`virtual_file_path` represents the file names and file system paths under which this file was found during extraction.
This can be useful for path-based analyses.
It has the structure `{'container_uid': ['path1', 'path2', ...], ...}`, where `container_uid` represents the UID of a
file the currently analyzed file was unpacked from (e.g. a file system or archive) and `pathX` represents the path
in the containing file. The values are lists of paths, since a file can be contained multiple times in the same
container.

`analyses` contains the analysis results of the plugins that are listed as `dependencies` in `MetaData` (see above).
The structure is as follows: `{'plugin_name': plugin_results}` (where `plugin_results` is an instance of the
respective plugin's schema class).

The `analyze` method always returns an instance of the plugin's schema.

### The `summarize` method

The summarize method allows creating entries in the summary of the analysis of individual files.
It is optional, so it is not mandatory to implement it (by default the plugin will create no summary entries).
These summary entries can then be found more easily from the firmware level than the individual analysis results.
Let's take a look at the signature:

```python
def summarize(self, result: Schema) -> list[str]:
    ...
```

The summarize method only receives the analysis result from the `analyze` method (in form of the plugin's schema) as
input.
Based on the analysis result, the summarize method creates the summary as a list of strings.
These strings normally represent categories of possible analysis results.
A list means that the file can have multiple summary entries.
For example the `file_type` plugin uses the MIME type as summary and the `software_components` plugin uses name and
version of matched software components as summary (so there can be multiple summary entries).
If there is no result, the summarize method should return an empty list.

### The `get_tags` method

Like the summarize method, the get_tags method is optional.
This means that no tags are set by default.
Tags are shown on the analysis page on the top left directly below the file's UID.
By default, tags are set for single files.
Optionally, they can be propagated, so that they also appear on the outer firmware container.
This allows to display critical information in a more visible way.
Each tag has a text, a tooltip (shown when hovering with the mouse over the tag) and a color.

The signature looks as follows:

```python
def get_tags(self, result: Schema, summary: list[str]) -> list[Tag]:
    ...
```

In addition to the analysis result from the `analyze` method (as schema), the `get_tags` method also receives the
summary (the result of the `summarize` method) as list of strings as input.
The output is a list of instances of the `Tag` class, which looks like this:

```python
class Tag(BaseModel):
    name: str
    value: str
    color: TagColor
    propagate: bool = False 
```

The attributes of the class have the following meaning:

- `name`: The name of the tag (displayed as text in the tag)
- `value`: Additional information (shown as tooltip)
- `color`: The color of the tag
- `name`: The name of the tag (displayed as text in the tag)
- `propagate`: Whether the tag should be shown in parent files (otherwise it is only shown on the file that was
  analyzed)

The colors represent Bootstrap 4 colors and can be found in `helperFunctions.tag.TagColor`:

```python
class TagColor(str, Enum):
    GRAY = 'secondary'
    BLUE = 'primary'
    GREEN = 'success'
    LIGHT_BLUE = 'info'
    ORANGE = 'warning'
    RED = 'danger'
    LIGHT = 'light'
    DARK = 'dark'
```

`LIGHT` represents a light gray and `DARK` represents a very dark gray (almost black).

### Configuration

If your plugin needs configuration options, you can add them to `src/config/fact-core-config.toml` in a custom section.
Your plugin's config entry could look for example similar to the one from the `cve_lookup` plugin:

```toml
[[backend.plugin]]
name = "cve_lookup"
processes = 4
# CVE scores greater or equal to this value are shown as "critical"
min-critical-score = 9.0
# match CVE entries without versions constraints (`false` by default due to the high risk of false positives)
match-any = false
```

In general, you can add arbitrary fields to your entry (only the name is mandatory, which should be identical to the 
one set in your plugin's metadata).
You can access the config entry from your plugin's code by first importing the configuration (by adding `import config`)
and then accessing the attribute like this:

```python
getattr(config.backend.plugin.get(self.metadata.name, {}), 'min-critical-score', 9.0)
getattr(config.backend.plugin.get(self.metadata.name, {}), 'match-any', False)
```

You can also configure the number of concurrent worker processes for your plugin this way by setting `processes = X` in
your plugin's configuration entry.
If no value is set here, the default value from `[backend.plugin-defaults]` will be used (by default this is set to 2).

> [!IMPORTANT]
> It is advisable for memory-intensive plugins to set a lower value (e.g. 1 or 2) while other, less resource-hungry
> plugins might set a value of (e.g. 4, 8) or higher (depending on your system).

### The internal folder

If your plugin's code is too large for a single module and you want to split it up into multiple files, or if you want
to add additional scripts or data files, you can put them in the optional `internal` folder in your plugin's directory.

### Writing tests

The file `./test/test_PLUGIN_NAME.py` in your plugin's folder contains your test code.
In general, FACT has quite a high code coverage, so if you intend to contribute to the core, tests will be necessary.
For internal development, tests might not be needed, though they might be helpful for debugging.

There is a handy decorator that can be used to access an instance of your plugin class which can be used to decorate
individual test functions or test classes:

```python
from io import FileIO
from pathlib import Path

import pytest

from ..code.YOUR_PLUGIN import AnalysisPlugin

TEST_DATA_DIR = Path(__file__).parent / 'data'
TEST_FILE = TEST_DATA_DIR / 'test_file.bin'


@pytest.mark.AnalysisPluginTestConfig(plugin_class=AnalysisPlugin)
def test_analyze(analysis_plugin):
    result = analysis_plugin.analyze(FileIO(TEST_FILE), {}, {})
    summary = analysis_plugin.summarize(result)
    
    assert ...
```

Test files should always be put in a `data` folder inside the `test` folder of your plugin.
You can access them as shown in the example above.
Note that by running the default tests (simply calling `pytest` from your FACT_core directory) all plugin tests will run
as well.
To run just the tests of your plugin you can run `pytest src/plugins/analysis/YOUR_PLUGIN`

## 2. Writing yara-based analysis plugins

A lot of analysis is based on simple pattern matching.
Therefore, FACT provides an addon that makes it easier to writie analysis plugins that use the [Yara](http://virustotal.github.io/yara/) pattern
matching tool.

Yara-based plugins are quite easy to write:
Store your Yara rule files to the signature directory (as seen in [0](#0-Introduction))
Add the following line to your plugin's `__init__` method:

```python
from analysis.plugin import AnalysisPluginV0, addons
...

class AnalysisPlugin(AnalysisPluginV0):
    ...
    def __init__(self):
        ...
        self._yara = addons.Yara(plugin=self)
``` 

You can iterate over matching rules using this construct in your `analyze` method:

```python
for match in self._yara.match(file_handle):
    ...
```

This will give you `yara.Match` objects (see the [official YARA docs](https://yara.readthedocs.io/en/stable/yarapython.html#yara.Match)). 
You can optionally use the handy `compat.yara_match_to_dict` function to convert these objects to Python dicts.

> [!IMPORTANT]
> Before using your plugin for the first time and after you change any YARA rules you need to run the script
> `src/compile_yara_signatures.py` to (re)compile your YARA rules. The reason for this is that the plugin uses the
> compiled rules which are located in `src/analysis/signatures` instead of the uncompiled rules).
