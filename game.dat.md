The `game.dat` file defines game properties and tells the engine to loads multiple other data files. 
| Name | Data Type | Defaults | Explanation |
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
You need to define a whole [Level](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/game/Level.java) class in JSON. See the example below.

## Examples
This is the Delver `game.dat` file.
```
{
    "tutorialLevel": {
        "class": "com.interrupt.dungeoneer.game.Level",
        "dungeonLevel":0,
        "levelName":"Wilderness",
        "fogStart":3,
        "fogEnd":50,
        "fogColor": { "r":0.2,"g":0.2,"b":0.6},
        "skyLightColor": { "r":0.5,"g":0.5,"b":0.65},
        "viewDistance": 50.0,
        "theme":"OUTDOOR",
        "generated":false,
        "wallPainter": { "0": [0, 0, 0, 0, 0, 0, 0, 7, 11], "11": [11, 11, 0] },
        "floorPainter": { "2": [2, 2, 2, 2, 2, 2, 12, 33], "54": [54,55,58] },
        "ceilPainter": { "1": [1, 1, 1, 1, 1, 1, 1, 32] },
        "levelFileName":"levels/tutorial.bin",
        "spawnMonsters": false,
        "actionMusic":"chase_ruins.mp3",
        "ambientSound":"env_outdoor.mp3",
        "ambientSoundVolume":"0.5"
    },
    "endingLevel": {
        "class": "com.interrupt.dungeoneer.game.Level",
        "dungeonLevel":0,
        "levelName":"???",
        "fogStart":3,
        "fogEnd":50,
        "fogColor": { "r":0,"g":0,"b":0},
        "skyLightColor": { "r":0.06,"g":0.06,"b":0.1},
        "viewDistance": 50.0,
        "theme":"OUTDOOR",
        "generated":false,
        "wallPainter": { "0": [0, 0, 0, 0, 0, 0, 0, 7, 11], "11": [11, 11, 0] },
        "floorPainter": { "2": [2, 2, 2, 2, 2, 2, 12, 33], "54": [54,55,58] },
        "ceilPainter": { "1": [1, 1, 1, 1, 1, 1, 1, 32] },
        "levelFileName":"levels/camp-ending.bin",
        "spawnMonsters": false,
        "actionMusic":"",
        "ambientSound":"env_outdoor.mp3",
        "ambientSoundVolume":"0.02"
    },
    "entityDataFiles": ["entities.dat"],
    "monsterDataFiles": ["monsters.dat"],
    "itemDataFiles": ["items.dat"],
    "playerDataFile": "player.dat",
    "playerJumpEnabled": false
}
```

It is also possible to load multiple entity/monster/item data files by separating them with commas. The filepaths are prepended with `assets/data/`. The example below shows how to load multiple monster data files, even from different paths.
```
{
    "$schema":"http://delverengine.com/jsonschema/current/dungeoneer/game/GameData.schema.json",
    "entityDataFiles": ["entities.dat"],
    "monsterDataFiles": ["monsters.dat", "monsters/monsters-cave.dat", "monsters/monsters-overworld.dat],
    "itemDataFiles": ["items.dat"],
    "playerDataFile": "player.dat",
    "playerJumpEnabled": true
}

```