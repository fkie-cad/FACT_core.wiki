# FACT - Developer's Manual

## Intro
FACT can be extended easily via plug-ins.
Additionally a [REST-API](rest-documentation) is available to connect external tools.
Thereby almost all features of the web-interface are available via [REST](rest-documentation) as well.

The following figures explain the workflow concept of FACT and should help to understand the overall concepts.
The first figure shows the initial analysis.
The second figure visualizes the compare feature.
Thereby compares can just be done on samples that have been unpacked and analyzed before.

[[images/fact_concept_initial_analysis.png|alt=fact initial analysis]]
[[images/fact_concept_compare.png|alt=fact compare]] 

As you can see, there are three types of plug-ins:
 * unpacker
 * analysis
 * compare

 The following manuals explain how to write these plug-ins.
 
## Manuals
 * [Analysis Plug-In Development Guide](analysis-plugin-development)
 * [Unpacker Plug-In Development Guide](unpacker-plugin-development)
 * [Compare Plug-In Development Guide](compare-plugin-development)
 * [REST Documentation](rest-documentation)

