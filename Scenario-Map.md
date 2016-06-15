This section describes the type and content of the scenario map at startup. It is saved alongside the remainder of the [[scenario config]] in the `scenario.json` file. 

There are two main types of maps: fixed (finite) and procedural (infinite). 

For fixed maps, the config lists the starting terrain and objects. The terrain comes in the form of a 2D array of the integral values of the `TerrainType` enum. The objects are specified as a list of `ObjectConstructor` instances which specify the type and custom properties of the entities created on game start. Both of these lists can be directly modified from inside the [[ShanoEditor|editor]]. 

Whatever the type of the map, one can write various [[scripts|scenario-scripts]] that modify all aspects of the game map. For example, randomized forest-type maps can be generated on map startup (or in the case of procedural maps, as soon as a map chunk is revealed [TODO]) by using noise primitives [TODO] entirely within scripts. 

# Properties


