# FACT - Developer's Manual

## Intro
FACT can be extended easily via plug-ins.
Additionally a [REST-API](rest-documentation) is available to connect external tools.
Thereby almost all features of the web-interface are available via [REST](rest-documentation) as well.

The following figures explain the workflow concept of FACT and should help to understand the overall concepts.

**FACT initial analysis**  
[[images/fact_concept_initial_analysis.png|alt=fact initial analysis]]

**FACT compare**
[[images/fact_concept_compare.png|alt=fact compare]] 

As you can see, there are three types of plug-ins (orange boxes):
 * [unpacker](unpacker-plugin-development)
 * [analysis](analysis-plugin-development)
 * [compare](compare-plugin-development)

The following manuals explain how to write these plug-ins.
 
## Manuals
:exclamation: Before you start developing your own plug-ins, have a look at our [coding guidlines](coding-guidelines).  
:exclamation: Futhermore set `throw_exceptions` in `src/config/main.cfg -> ExperteSettings` to `true`.   
:question: If you have any questions or problems regarding plug-in development, do not hesitate to [ask](https://github.com/fkie-cad/FACT_core/issues/new).

You can develop your plug-in in your own repository under your favorite license.
It can be added to a local FACT installation as git submodule:

```sh
git submodule add https://github.com/YOUR_REPO_PATH.git src/plugins/[anlysis|unpacker|compare]/NAME_OF_YOUR_PLUG-IN
```

:memo: If you developed a plug-in please tell us about it.
We are going to provide a list of all available plug-ins. 

 * [Analysis Plug-In Development Guide](analysis-plugin-development)
 * [Compare Plug-In Development Guide](compare-plugin-development)
 * [Unpacker Plug-In Development Guide](unpacker-plugin-development)
 * [REST Documentation](rest-documentation)

