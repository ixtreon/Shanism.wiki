## Scenarios
A scenario can be anything between a simple modification of an existing map to a shanistic, wild journey in a retardedly simplistic 2D world. At its core each scenario consists of a basic configuration along with a number of source files that specify the objects and scripts in the game. 

### Configuration
Each scenario is identified by a single `scenario.json` file placed in the root scenario directory. This file contains information such as the scenario name and description, the [[map definition|scenario-map]] and the content listing of all [[textures|scenario-textures]] and [[models|scenario-models]] used with it. 

### Code
Scenarios can (and should!) also contain a bunch of C# source code files, most broadly categorized into [[in-game objects|scenario-objects]] and [[custom scripts|scenario-scripts]] controlling the game flow. The idea is to be able to recreate a wide array of a typical RPG scenario with relatively little effort. 
