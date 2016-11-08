# Welcome to the Shanism wiki!

Shanism is a highly extendable top-down 2D RPG platform. It is intended as a tool for learning programming in a "serious" (sic) language such as C#. It exposes an API which allows you to build different kinds of games such as single- or multi-player RPGs, battle arenas, or even arcade games. 

It is written in C# and all of the scripting is done in C#, too, by (ab)using the powers of the [Roslyn](https://github.com/dotnet/roslyn) compiler. 

### Overview

The game consists of three main projects - the Client, the Editor and the (dedicated) Server. 

Under the hood the main game uses a standard client-server architecture with some code common to both parts - respectively the `Client`, `Engine` and `Common` projects in the `Game` folder. In the same folder you can also find the `Network` project which contains the network translation layer. 

### Third-Party Libraries

The game uses a number of helper libraries, situated in the `lib` folder. This includes a custom logging library (IxLog) and a number of third-party libraries such as `MGWinFormsControls` which is used to integrate MonoGame with the WinForms (!!) based Editor. 