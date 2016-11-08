A buff is any timed or semi-permanent effect that modifies one or more of the statistics of a unit. The bonuses provided by buffs can be positive, negative or both (e.g. increase damage at the cost of HP regen). 

While typically a buff gets a fixed duration, it is possible to make (semi-)permanent buffs by setting their duration to zero. These buffs get useful when developing more advanced abilities, e.g. by stunning hooked units until the hook is retracted. 

In-game applications of buffs are called _buff instances_. A buff instance consists of the buff that was applied, along with extra information such as the caster, target, number of stacks, and remaining duration of the applied buff. 

## Buff Events
Buffs provide a number of virtual methods which get executed for every application on the buff.

| Event     |  Description |
|-----------|--------------|
| OnApplied | Run whenever a buff instance is applied or re-applied to an unit. |
| OnRefresh | Run whenever a buff instance is refreshed on a unit. |
| OnExpired | Run whenever a buff instance expires. |
| OnUpdate  | Run once every update frame, for each buff instance applied to a unit on the map. |