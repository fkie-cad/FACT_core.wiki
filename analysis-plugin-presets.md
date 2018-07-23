# Analysis Plugin Presets

It is possible to create custom sets of plugins that will be run together in an analysis.  
These will be available through the Upload menu as an Analysis Preset dropdown, as can be seen in the following screenshots.  

[[images/fact_preset_default.png|alt=plugin preset default]]

[[images/fact_preset_custom.png|alt=plugin preset custom]]

To make a custom set, the config file main.cfg needs to be adjusted.  
Simply add a new line to [default_plugins] that is structured like this:  
PRESET_NAME = PLUGIN_1, PLUGIN_2

```python
[default_plugins]
# choose preselected plugins
default = cpu_architecture, crypto_material, exploit_mitigations, known_vulnerabilities, software_components, users_and_passwords
minimal = 
# If required, choose a custom set of plugins, as in the example below
# custom = init_systems, printable_strings
PRESET_NAME = PLUGIN_1, PLUGIN_2
```