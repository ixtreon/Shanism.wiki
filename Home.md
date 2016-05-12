# Welcome to the ShanoRPG wiki!

ShanoRpg is a highly extendable top-down 2D RPG platform. It is written in C# and all of the scripting is done in C#, too, by (ab)using the powers of the [Roslyn](https://github.com/dotnet/roslyn) compiler. 

### Overview

The game consists of three main projects - the Launcher, the Editor and the (dedicated) Server. 

Under the hood the main game uses a standard client-server architecture with some code common to both parts - respectively the `Client`, `Server` and `IO` projects in the `Game` folder. In the same folder you can also find the `Local` project which serves as a glue for playing single-player games, and the `Network` project which contains the network management and translation layer. 

### Third-Party Libraries

The game uses a number of 3rd party libraries which are situated in the `lib` folder. This includes the logging library (IxLog) and a serializer for dynamic types (IxSerializer). 