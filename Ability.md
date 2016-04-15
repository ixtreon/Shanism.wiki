Abilities are custom actions that in-game [[units|Unit]] can perform. Each unit keeps a list of the abilities it possesses and each ability is associated with the unit that owns it (see `Ability.Owner`). 

The way an ability is used is determined by its `TargetType`, i.e. it can be passive, instant-cast or targeted. Abilities also have a number of standard properties such as cooldown, cast range, mana cost specific to them. 

Custom abilities can be created by extending the `Ability` class and overriding one of the virtual methods that gets run by the engine in response to in-game events. Here's a list of the methods that can be used:

| Event     |  Description |
|-----------|--------------|
| OnLearned | Run once when the owner of the ability is initially assigned. |
| OnCast    | Run whenever the ability is cast. Unused with passive abilities. |
| OnUpdate  | Run every update frame, as long as the ability is owned by an active unit on the map. |

