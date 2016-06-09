# Scenario Object: Unit

A unit is the principal type of _entity_ in the ShanoRPG. In contrast to [[effects|effect]] and [[doodads|doodad]], units have advanced update logic that allows them to interact with other entities in the game world. To this end, units have a bunch of common stats, can walk around the game world, and use various [[abilities|ability]] to affect the world around them. 

The update logic of the `Unit` class is structured into a number of _UnitSystems_. Short description of each can be found in the 

## Unit Systems

Operating on individual units, these systems' update logic affects only their owner's state. As such multiple instances with different owners are allowed to run in parallel. In the [[engine]] this is achieved by concurrently updating all map bins. 

### Ability

  Allows units to cast [[abilities|ability]], tracks a unit's casting progress, and updates the state (e.g. cooldown) of its abilities. 

### Behaviour
  Defines an active [[behaviour]] for each unit, which governs the way it acts in the game world. The output of a behaviour is a single order to be followed by the unit. Built around a [subsumption architecture](https://en.wikipedia.org/wiki/Subsumption_architecture) at its core. Used to implement AI for all non-playable units. 

### Buff
  Keeps units' [[buffs|buff]], their application, effects and expiration

### Stats
  Updates units' [[stats]] from buffs and other stats' values. 

### Orders
  Maintains and processes the current [[order]] of an unit. 

### Range
  Keeps track of the _range events_ of a unit to notify it of nearby objects. 

### Vision
  Registers a _range event_ which keeps track of the objects around a given unit. 

### Movement
  Handles running around (rather than teleporting) in the world. Could probably be part of the orders system, but there may be a reason it isn't..