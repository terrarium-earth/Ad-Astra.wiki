Ad Astra! currently only has one galazy, the Milky Way, however, you can add more.

To do this, create a folder inside `assets/my_id/planet_resources/` called `galaxy`
Then, create a json file with the name of your galaxy

Paste this into your json file

```json
{
  "galaxy": "my_id:my_galaxy",
  "texture": "my_id:textures/sky/my_galaxy_texture.png",
  "button_color": "purple",
  "scale": 250
}
```

- `galaxy` the id of the galaxy
- `texture` the texture of the rotating galaxy. This can be anything, such as a custom texture you can place
  in `assets/my_id/textures/sky/my_galaxy_texture.png` or a vanilla texture such as `minecraft:textures/block/dirt.png`
- `button_color` the color of the galaxy button
- `scale` the size of the galaxy

You can find the values for Ad Astra's galaxies [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/assets/ad_astra/planet_resources/galaxy)