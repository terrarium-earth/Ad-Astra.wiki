Ad Astra! currently has two solar systems, Solar System and Proxima Centauri, however, you can create a new solar system
in the planet selection screen.

To do this, create a folder inside `assets/my_id/planet_resources/` called `solar_systems`
Then, create a json file with the name of your solar system

Paste this into your json file

```json
{
  "galaxy": "ad_astra:milky_way",
  "solar_system": "my_id:my_solar_system",
  "sun": "ad_astra:textures/sky/gui/sun.png",
  "sun_scale": 15,
  "button_color": "blue",
  "ring_color": {
    "r": 36,
    "g": 50,
    "b": 123,
    "a": 200
  }
}
```

- `galaxy` the id of the galaxy the planet will be in
- `solar_system` the id of the solar system
- `texture` the texture of the sun. This can be anything, such as a custom texture you can place
  in `assets/my_id/textures/sky/my_sun_texture.png` or a vanilla texture such as `minecraft:textures/block/dirt.png`
- `sun_scale` the size of the sun
- `button_color` the color of the solar system button
- `ring_color` the color of all the rings inside this solar system. You'll need a `color` object with `r`, `g`, `b`,
  and `a` values.

  You can find the values for Ad Astra's solar
  systems [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/assets/ad_astra/planet_resources/solar_systems)