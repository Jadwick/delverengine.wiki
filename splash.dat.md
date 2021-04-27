The `splash.dat` file defines the splash screen you see when you load up the game, and the main menu background.
| Name | Data Type | Default | Explanation |
| --- | --- | --- | --- |
| backgroundLevel | String | "levels/temple-splash.bin" | The background level loaded at the main menu. |
| backgroundImage | String | "splash/Delver-Menu-BG.png" | Background image filepath. |
| logoImage | String | "splash/Delver-Logo.png" | Splash screen logo filepath. |
| music | String | "title.mp3" | Splash screen music filepath. |
| fogStart | float | 3 | Fog start distance for background level. |
| fogEnd | float | 15 | Fog ending distance for background level. |

## Example
```
{
    "$schema": "http://delverengine.com/jsonschema/current/dungeoneer/screens/SplashScreenInfo.schema.json",
	"backgroundLevel": "levels/splash.bin",
	"backgroundImage": "splash/Delver-Menu-BG.png",
	"logoImage": "splash/Delver-Logo.png",
	"logoFilter": true,
	"music": "title.mp3"
}
```