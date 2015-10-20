## Scenarios
A scenario can be anything between a simple modification of an existing map to a shanistic, wild journey in a retardedly simple 2D world. 

### scenario.json
Each scenario is identified by a single `scenario.json` file placed in the root scenario directory. This file contains information such as the scenario name, description, [[map definition|scenario-map]] and a listing of the [[textures|scenario-textures]] and [[models|scenario-models]] used by it. 

### Code
Scenarios can (and should) also contain a bunch of C# source code files, most broadly categorized into [[object definitions|scenario-objects]] and [[custom scripts|scenario-scripts]]. These files allow you to modify every aspect of the game by defining your own [[heroes|scenario-obj-heroes]], [[abilities|scenario-obj-abilities]], [[special effects|scenario-obj-effects]] or whatever, as well as implementing custom high-level logic via scripts. 