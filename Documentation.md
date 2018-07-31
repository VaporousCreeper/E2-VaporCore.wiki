Description
---
Useful custom e2 functions that can be used for projects

Abuse Prevention 
---
Some functions have a log to print the the target's console to just coded for the caller(can only target himself) this may change from a future addon/mod

## Console Commands
| Command | Description | Default | Execution Side | Version When Updated |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| vaporcore_advHintPlayer_enable | Enables/Disables advHintPlayer function | 1 | Server | 1.0 |
| vaporcore_playLocalSound_enable | Enables/Disables playLocalSound function | 1 | Server | 1.0 |


## E2 Functions
| Function | Description | Takes | Return Type | Version When Updated |
| ------------- | ------------- | ------------- | ------------- |---|
| canAdvHint | Returns 1 if advHintPlayer function enabled | None | Number | 1.0 |
| advHintPlayer | Hints a ply with text with the icon enum (http://wiki.garrysmod.com/page/Enums/NOTIFY use the Decimal) and it prints on the console who it was from | E:SNN | Void | 1.0 |
| canPlayLocalSound | Returns 1 if advHintPlayer function enabled | None | Number | 1.0 |
| playLocalSound | Plays a sound that you can only hear | S | Void | 1.0 |
| nearestEntity | Gets the nearest entity from origin pos | V:A | Entity | 1.0 |
| nearestEntityDistance | Gets the closest distance from origin pos | V:A | Number | 1.0 |
| findAllByModel | Gets all entitys with same model | S | Array or Table | 1.0.1 |
| findAllByClass | Gets all entitys with same class | S | Array or Table | 1.0.1 |

## Examples
```
print(canAdvHint())
```
Output: 1
It's printing convar "vaporcore_advHintPlayer_enable"
```
owner():advHintPlayer("test",1,1)
```
Output: 
It's hinting the the owner of the chip saying test with error enum and 1 second delay

print(canAdvHint())
Output: 1

playLocalSound("test")
Output: plays a sound on the caller that he can only hear

print(entity():pos():nearestEntity(findAllByClass("player")))
Output: Player [1] [VaporousCreeper]

print(entity():pos():nearestEntityDistance(findAllByClass("player")))
Output: 6.0917723913

print(findAllByModel("models/props_borealis/bluebarrel001.mdl"):count())
Output: 2

print(findAllByClass("prop_*"):count())
Output: 6
```