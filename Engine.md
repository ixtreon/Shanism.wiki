The game engine lies here...


The ShanoRPG engine is built around a standard game loop that is run on a separate thread from the drawing thread. Inside this loop all the action is divided between a number of _game systems_ that are run sequentially. These are the map, scripting, and network systems. 

[[Unit]] updates are done in parallel across the different parts (bins) of the map with all the work delegated to _per-unit systems_ that update the state of their owner. As such multiple instances with different owners are allowed to run in parallel. 

# Game Systems

Game systems are run sequentially with each game tick. 

## Map

The map system divides all entities into [fixed-size bins](https://en.wikipedia.org/wiki/Bin_(computational_geometry)). Bins were chosen instead of more complex methods since the assumption is that most queries are of fixed size relative to e.g. the size of the game window. This also allows running bin updates in parallel with consistent answers to concurrent queries. 

The map system's main role is to keep an up-to-date spatial representation of all entities in the game (that is, their bin id) and to continuously update their state. The only base class that has significant `Update(int)` overhead is the [[Unit]] class which has its own type of sub-systems. 

## Scripting

**Please note there is currently no sandboxing of user code**

The scripting system is responsible for running all user code. While scripts are forbidden from spawning multiple threads, they are free to use the async/await keywords to introduce asynchronous code. The main role of the scripting system is to continuously run the update method of a custom type of a [SynchronizationContext](https://msdn.microsoft.com/en-us/library/system.threading.synchronizationcontext(v=vs.110).aspx) which takes care of the asynchronous execution of async code on the main thread, without the need to involve the .NET thread pool (which is the default behaviour). 

## Network

Not to be confused with the [[Network]] project, this module maintains a single instance of the `Shanism.Network.NServer` class that handles all network-related activity. 