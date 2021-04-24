The `animations.dat` file defines animations for items held in your hand. It is automatically loaded by the engine.

## Animation Schema
To create a new animation for your game, extend the file by adding a new object to the animations array. Each animation needs a unique name. Naming convention uses a lower-case letter for the first word and an uppercase letter for the first letter of any word following it. For example if we wanted to make an animation for a staff we could call it `staffAttack`. Additionally, every animation is made from a [`LerpedAnimation`](https://github.com/Interrupt/delverengine/blob/master/Dungeoneer/src/com/interrupt/dungeoneer/gfx/animation/lerp3d/LerpedAnimation.java) Java class, so we need to define that in JSON. The ellipses here indicate the rest of the file.
```
{
    "$schema": "http://delverengine.com/jsonschema/current/filetypes/animations.dat",
    "animations": {
        "staffAttack": {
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

