# FACT - Developer's Manual

## Intro
FACT can be extended easily via plug-ins.
Additionally a [REST-API](doku_rest) is available to connect external tools.
Thereby almost all features of the web-interface are available via [REST](doku_rest) as well.

The following figures explain the workflow concept of FACT and should help to understand the overall concepts.
The first figure shows the initial analysis.
The second figure visualizes the compare feature.
Thereby compares can just be done on samples that have been unpacked and analyzed before.

[[https://github.com/fkie-cad/FACT_core/blob/master/docs/images/fact_concept.png|alt=fact initial analysis]]
[[https://github.com/fkie-cad/FACT_core/blob/master/docs/images/fact_concept_compare.png|alt=fact compare]] 

As you can see, there are three types of plug-ins:
 * unpacker
 * analysis
 * compare

 The following manuals explain how to write these plug-ins.
 
## Manuals
 * [Analysis Plug-In Development Guide](manual_analysis-plug-in_dev)
 * [Unpacker Plug-In Development Guide](manual_unpacker-plug-in_dev)
 * [Compare Plug-In Development Guide](manual_compare-plug-in_dev)
 * [REST Documentation](doku_rest)

