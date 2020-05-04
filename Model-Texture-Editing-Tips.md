## Models

For importing models use [this tool](https://github.com/KillzXGaming/Switch-Toolbox/releases).

ACNH uses a resource table to keep track of file size limits. Keep files sizes down as much as possible when modding.

For importing models, you should go to the advanced tab and make the formats these.

![](https://i.imgur.com/PCb5hSZ.png)

This will reduces the size much more even if the vertex count is greater than original.

Remove unnecessary data. 

![](https://i.imgur.com/iFHPgR6.png)

You only need what the original mesh uses.

![](https://i.imgur.com/bTEm7PY.png)

To automatically keep these the same you can keep the mesh names the same as original and use these inject settings.

![](https://i.imgur.com/pgXd0tl.png)

Now with that all done the model should be good enough to go in game.

## Textures

### Mix texture

Select the material of your model and go to the shader options tab

![](https://i.imgur.com/n6xFXOu.png)

These options will determine what channel to use as labeled like material_select_EFFECT_channel.

* 0 = Red
* 1 = Green
* 2 = Blue
* 3 = Alpha

Note not all types are used and may default to 0. Metalness is often used for the red channel.

Select the mix texture. Notice how the channels look like.

![](https://i.imgur.com/HK37I3x.png)

* Red channel is black. If this object was metal then it would be white.
* Green is ambient occlusion. 
* Blue is roughness.

Keep in mind the game still uses alpha for roughness as I showed in the options.

This is done from these channel selectors. Make sure these match the original mix texture after you replaced it!!!

![](https://i.imgur.com/LAI5Vgq.png)
