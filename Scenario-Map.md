This section describes a part of a custom scenario's configuration

# Size
The map of a scenario can be either _fixed_ (of finite size) or _procedural_ (of practically infinite size). 

# Layers
Maps consist of two layers - terrain and objects. Each scenario defines the starting terrain grid, as well as the initial objects to be placed on the map. 

# Creation
When creating _fixed maps_ both the terrain and objects are saved in the scenario configuration and can be directly modified from inside the [[ShanoEditor|editor]]. 

In the case of _procedural maps_ the scenario should provide callbacks that generate the terrain and/or units for each map chunk given its id. There is an existing, not fully integrated pipeline that uses a [[coherent noise library|https://github.com/rthome/SharpNoise]] to generate weird-looking "random" maps. 