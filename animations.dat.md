The `animations.dat` file defines animations for items held in your hand. It is automatically loaded by the engine.

## Animation Schema
To create a new animation for your game, extend the file by adding a new object to the animations array. Each animation needs a unique name. Naming convention uses a lower-case letter for the first word and an uppercase letter for the first letter of any word following it. For example if we wanted to make a "charging" animation for a staff we could call it `staffCharge`. Additionally, every animation is made from a [`LerpedAnimation`](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/gfx/animation/lerp3d/LerpedAnimation.java) Java class, so we need to define that in JSON. The ellipses here indicate the rest of the file.
```
{
    "$schema": "http://delverengine.com/jsonschema/current/filetypes/animations.dat",
    "animations": {
        "staffCharge": {
            "class": "com.interrupt.dungeoneer.gfx.animation.lerp3d.LerpedAnimation",
        }

...
    }
}
```

The [`LerpedAnimation`](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/gfx/animation/lerp3d/LerpedAnimation.java) class has the following commonly used properties.

| Name | Data Type | Default | Explanation |
| --- | --- | --- | --- |
| speed | float | 1.0 | Scale at which the animation plays. Numbers above 1.0 make the animation faster. |
| actionTime | float | 6.0 | The amount of time in seconds before the action related with the item happens. For a staff it would be how long until it hits an enemy. |
| frames | array of [`LerpFrame`](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/gfx/animation/lerp3d/LerpFrame.java) objects | *empty* | An array of frames you will define for the animation. |
| startTexOffset | int | 0 | Starting sprite index |
|endTexOffset | int | 0 | Ending sprite index |

Next we need to add an array of [`LerpFrame`](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/gfx/animation/lerp3d/LerpFrame.java) objects to the animation. We can add as many as we need to complete our animation. For simplicity this animation is identical to the `swordCharge` animation. If you are making an "attack" animation remember to set your last frame back to it's original location by setting your `transform` and `rotation` matrices back to `0, 0, 0`.
```
{
    "$schema": "http://delverengine.com/jsonschema/current/filetypes/animations.dat",
    "animations": {
        "staffAttack": {
            "class": "com.interrupt.dungeoneer.gfx.animation.lerp3d.LerpedAnimation",
            "frames": [
                {
                    "transform": { "x": 0, "y": 0, "z": 0 },
                    "rotation": { "x": 0, "y": 0, "z": 0 },
                    "length": 0.5
                },
                {
                    "transform": { "x": 0, "y": 0.15, "z": -0.2 },
                    "rotation": { "x": 0, "y": 0, "z": -65 },
                    "length": 1.0
                }
            ]
        }

...
    }
}
```

[`LerpFrame`](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/gfx/animation/lerp3d/LerpFrame.java) objects have the following properties.
| Name | Data Type | Default | Explanation |
| --- | --- | --- | --- |
| transform | Vector3 | 0, 0, 0 | Matrix which will translate the item in the player's view. |
| rotation | Vector3 | 0, 0, 0 | Matrix that will rotate the item in the player's view. |
| length | float | 1.0 | Length of frame in seconds. |
