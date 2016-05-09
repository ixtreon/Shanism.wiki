# Welcome to the ShanoRPG wiki!

ShanoRpg is a highly extendable top-down 2D RPG platform. It is written in C# and all of the scripting is done in C#, too, by (ab)using the powers of the [Roslyn](https://github.com/dotnet/roslyn) compiler. 

## Overview

The game consists of three main projects - the main game (the ShanoRPG), a map editor (the ShanoEditor), and a dedicated server (guess? ShanoNetwork). 

Under the hood the main game utilises a client-server model with some code common to both parts - these are `Client`, `Server` and `IO` projects in the `Game` folder. In the same folder you can find two more projects: `Local` serves as a glue for playing single-player games by providing a one-liner to launch the client and the engine together; the `Network` project contains the network management and translation layer. 



[TODO: /lib, ScenarioLib, Launcher, Editor, Server]