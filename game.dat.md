The `game.dat` file defines game properties and tells the engine to loads multiple other data files. 
| Name | Type | Defaults | Explanation |
| --- | --- | --- | --- |
| class | String| "com.interrupt.dungeoneer.game.GameData" | Fully-qualified Java class name |
| tutorialLevel | [Level Schema](game.dat#level-schema) | *null* | Tutorial level. Shown when starting a new save slot. |
| endingLevel | [Level Schema](game.dat#level-schema) | *null* | End level. Shown when the game is beaten. |
| entityDataFiles | String Array | "entities.dat" | A comma separated list of filepaths to load entity data |
| monsterDataFiles | String Array | "monsters.dat" | A comma separated list of filepaths to load monster data |
| itemDataFiles | String Array | "items.dat" | A comma separated list of filepaths to load item data |
| playerDataFile | String | "player.dat" | Filepath of player data |
| playerJumpEnabled| Boolean | false | Is the player allowed to jump? |

## Level Schema


## Examples