The game engine lies here...


The ShanoRPG engine is built around a standard game loop that is run on a separate thread from the drawing thread. Inside this loop all the action is divided between a number of _game systems_ that are run sequentially. These are the map, scripting, and network systems. 

[[Unit]] updates are done in parallel across the different parts (bins) of the map with all the work delegated to _per-unit systems_ (these run sequentially in the context of a single unit) that update the different aspects of its state. 

# Game Systems

## Map

The mapping system is overly complex. 

It divides all entities into [fixed-size bins](https://en.wikipedia.org/wiki/Bin_(computational_geometry)). Bins were chosen instead of more complex methods since the assumption is that most queries are of fixed size relative to e.g. the size of the game window. This also permits a design where the map supports concurrent reads and writes. 

The map system's main role is to keep an up-to-date spatial representation of the entities (i.e. their bin id) but also to let them update their state. While most entities have little to no update code (e.g. doodads, effects) the [[Unit]] class is an exception with its various _unit systems_. 

## Scripting

The scripting system is responsible for running all user code. **Please note there is currently no sandboxing of user code**. While scripts are forbidden from spawning multiple threads, they are free to use the async/await keywords to introduce asynchronous code. The main role of the scripting system is to continuously run the update method of a custom type of a [SynchronizationContext](https://msdn.microsoft.com/en-us/library/system.threading.synchronizationcontext(v=vs.110).aspx) which takes care of the asynchronous execution of async code on the main thread, without the need to involve the .NET thread pool (which is the default behaviour). 

## Network

Not to be confused with the [[Network]] project, this module updates the engine's instance of the said project's main class (an `NServer`) which handles all network-related activity. 

# Unit Systems

[TODO]