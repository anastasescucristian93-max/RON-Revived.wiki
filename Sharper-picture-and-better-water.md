The map, units and buildings look clearer and less washed out, and seas, lakes and rivers come alive. The interface is not touched: the new code runs in the game's own last picture passes, before the interface is drawn.

| Before | After |
|---|---|
| <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/lake_old.jpg" width="400"> | <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/lake_new.jpg" width="400"> |

*In game, the same moment: the game's own picture on the left of the line, the new one on the right*

| Before | After |
|---|---|
| <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/water_old.jpg" width="400"> | <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/water_new.jpg" width="400"> |

*Water up close: clearer waves, the sky's light on their sides*

| Before | After |
|---|---|
| <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/land_old.jpg" width="400"> | <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/land_new.jpg" width="400"> |

*Trees and grass up close: sharper detail, deeper shade*

| Before | After |
|---|---|
| <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/snow_old.jpg" width="400"> | <img src="https://raw.githubusercontent.com/anastasescucristian93-max/RON-Revived/main/site/RON_Revived/assets/graphics/snow_new.jpg" width="400"> |

*A snowy map: the bricks, logs and snow stand out. Made from a screenshot with the same maths as the game uses*

### The picture

- **Sharper:** fine detail (bricks, roofs, logs, leaves, terrain) stands out more, without bright outlines around things.
- **Richer colour:** slightly deeper blacks, a little more contrast, more colour in the dull tones (strong colours are left alone) and the corners of the map a little darker.
- **Smoother edges with bloom off:** the game's own anti-aliasing did nothing then; it works again.

### The water

- **Livelier:** clearer small waves, sunlight sparkling on them and the sky's light on their sides.
- **Reflections** *(in testing)*: buildings and units on the far shore show in the water. The game had reflections, but they looked only half a tile away and almost never showed anything. They need the game's high water quality.

- **Compare it yourself:** in a game, **Ctrl+F10** shows the game's own picture on the left half of the screen and the new one on the right; **Ctrl+F9** turns the new look off and on.
- Every part can be changed or turned off under `[graphics]` in `ron_camera.ini` (see <Settings>). Sharpening needs the game's Anti-Aliasing on, which is the default.
- Only your own screen changes, so it is safe in multiplayer.
