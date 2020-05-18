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
## Steam Workshop Functions
| Function | Description | Takes | Return Type | Version When Updated |
| ------------- | ------------- | ------------- | ------------- |---|
| canAdvHint | Returns 1 if advHintPlayer function enabled | Void | N | 1.0 |
| advHintPlayer | Hints a ply with text with the icon enum (http://wiki.garrysmod.com/page/Enums/NOTIFY use the Decimal) and it prints on the console who it was from | E:SNN | Void | 1.0 |
| canPlayLocalSound | Returns 1 if advHintPlayer function enabled | Void | N | 1.0 |
| playLocalSound | Plays a sound that you can only hear | S | Void | 1.0 |
| nearestEntity | Gets the nearest entity from origin pos | V:A | E | 1.0 |
| nearestEntityDistance | Gets the closest distance from origin pos (Warning: This function is getting deleted in the next update of the steam branch.) | V:A | Number | 1.0 |
| findAllByModel | Gets all entitys with same model (Note: This function is getting renamed to entitysByModel.) | S | Array | 1.0.1 |
| findAllByClass | Gets all entitys with same class (Note: This function is getting renamed to entitysByClass.)| S | Array | 1.0.1 |

## Developer Version Functions
These functions are not in the steam workshop version of the core.
| Function | Description | Takes | Return Type | Version When Updated |
| ------------- | ------------- | ------------- | ------------- |---|
| playLocalSound | Plays a ui sound that your target can only hear | Nothing | E:S | 1.0.4 |
| entitys | Returns an array of all existing entitys in the world | Nothing | A | 1.0.4 |
| timer | Starts a timer with repetitions, 0 for infinite | Nothing | SNN | 1.0.3 |
| timerRepsLeft | Returns the amount of repetitions left of a timer, 0 for infinite and -1 for not existing | N | S | 1.0.3 |
| timerExists | Checks for a timer's existence | N | S | 1.0.3 |

## Examples
```
print(canAdvHint())
Output: 1
```
It's printing convar's variable `vaporcore_advHintPlayer_enable`

```
owner():advHintPlayer("test",1,1)
Output: 
```
It's hinting the the owner of the chip saying test with error enum and 1 second delay

```
print(canPlayLocalSound())
Output: 1
```
It's printing convar's variable `vaporcore_playLocalSound_enable`

```
playLocalSound("test.mp3")
Output: Plays UI sound "test.mp3"
```
It's plays a UI sound in this case `test.mp3` that the caller can only hear

```
print(entity():pos():nearestEntity(findAllByClass("player")))
Output: Player [1] [VaporousCreeper]
```
Whats it's doing is getting the chip's pos and it's finding the `nearestEntity` in the array/table in that case is a player

```
print(entity():pos():nearestEntityDistance(findAllByClass("player")))
Output: 6.0917723913
```
Same thing as nearestEntity but it's outputting the distance

```
print(findAllByModel("models/props_borealis/bluebarrel001.mdl"):count())
Output: 2
```
It's counting all entitys that has a model of `models/props_borealis/bluebarrel001.mdl`

```
print(findAllByClass("prop_*"):count())
Output: 6
```
It's counting all entitys that has a class that starts off with `prop_`