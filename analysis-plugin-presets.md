# Analysis Plugin Presets

It is possible to create custom sets of plugins that will be run together in an analysis.  
These will be available through the Upload menu as an Analysis Preset dropdown, as can be seen in the following screenshots.  

[[images/fact_preset_default.png|alt=plugin preset default]]

[[images/fact_preset_custom.png|alt=plugin preset custom]]

To make a custom set, the config file main.cfg needs to be adjusted.  
To this end, simply add a line to [default_plugins] that reads similar to this:  
custom = plugin_1, plugin_2