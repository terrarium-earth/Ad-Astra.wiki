You can create your own planet rings to display in the planet selection screen.

To do this, create a folder inside `assets/my_id/planet_resources/` called `planet_rings`
Then, create a json file with the name of your planet

Paste this into your json file

```json
{
  "galaxy": "ad_astra:milky_way",
  "solar_system": "ad_astra:solar_system",
  "texture": "my_id:textures/sky/my_planet_texture.png",
  "speed": 365,
  "scale": 12,
  "radius": 3.0
}
```

- `galaxy` the id of the galaxy the planet will be in
- `solar_system` the id of the solar system the planet will be in
- `texture` the texture of the planet. This can be anything, such as a custom texture you can place
  in `assets/my_id/textures/sky/my_planet_texture.png` or a vanilla texture such as `minecraft:textures/block/dirt.png`
- `speed` how fast the planet rotates around the sun
- `scale` the size of the planet
- `radius` how far away the planet is from the sun

You can find the values for Ad Astra's planet
rings [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/assets/ad_astra/planet_resources/planet_rings)