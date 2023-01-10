Ad Astra! allows you to create custom planet skies without any programming.

First, you'll need to create a few folders.

1. Create a folder called `assets`
2. Inside of that, create a folder with the id of your resourcepack, In this example, it's `my_id`
3. Inside of that, create a folder called `planet_resources`
4. Inside of that, create a folder called `planets`
5. Inside of that, create a json file with the name of the dimension. In this example, the planet will be
   called `my_dimension_orbit`

In the new json file, paste this:

```json
{
  "world": "ad_astra:my_dimension_orbit",
  "stars": {
    "fancy_count": 13000,
    "fast_count": 6000,
    "colored_stars": true,
    "daylight_visible": true
  },
  "sunset_color": "vanilla",
  "dimension_effects": {
    "type": "none"
  },
  "cloud_effects": "none",
  "weather_effects": "none",
  "horizon_angle": 0,
  "sky_objects": [
    {
      "texture": "ad_astra:textures/sky/sun.png",
      "blending": true,
      "render_type": "dynamic",
      "scale": 45.0,
      "rotation": [
        0.0,
        -90.0,
        0.0
      ]
    },
    {
      "texture": "my_id:textures/sky/my_planet_texture.png",
      "blending": false,
      "render_type": "scaling",
      "scale": 1.0,
      "rotation": [
        180.0,
        180.0,
        0.0
      ]
    },
    {
      "texture": "my_id:textures/sky/my_planet_texture.png",
      "blending": true,
      "render_type": "scaling",
      "scale": 3.0,
      "color": {
        "r": 255,
        "g": 255,
        "b": 230
      },
      "rotation": [
        180.0,
        180.0,
        0.0
      ]
    }
  ]
}
```

Replace `my_planet_texture.png` with the planet texture. This can be anything, such as a custom texture you can place
in `assets/my_id/textures/sky/my_planet_texture.png` or a vanilla texture such as `minecraft:textures/block/dirt.png`

- `world` is the dimension id of the planet. This is the same as the name of the json file
- `stars` is the star configuration
    - `fancy_count` is the number of stars that will be rendered in fancy graphics
      mode
    - `fast_count` is the number of stars that will be rendered in fast graphics mode
    - `colored_stars` determines
      whether the stars will be colored or not
    - `daylight_visible` determines whether the stars will be visible or not
      during the day
- `sunset_color` is the color of the sunset. This can be `vanilla` or `mars` for a blue-ish sunset
- `dimension_effects` the special effects to apply to this dimension. can be:
    - `none` removes the sunrise color
    - `simple` applies the vanilla dimension special effects
    - `colored_horizon` sky and fog have on fixed color. You'll also need a `color` object with `r`, `g`, and `b`
      values.
    - `foggy_reversed` thick fog is applied to the dimension
- `cloud_effects` the cloud effects to apply to this dimension. can be:
    - `none` no clouds
    - `vanilla` uses vanilla clouds
    - `venus` uses yellowy orange clouds
- `weather_effects` the weather effects to apply to this dimension. can be:
    - `none` no weather
    - `vanilla` uses vanilla weather
    - `venus` acid rain
- `horizon_angle` the rotation of the horizon. For example, setting this to 180 would make the sun set in the opposite
  direction
- `sky_objects` objects to render in the sky, such as the sun, planets, etc
    - `texture` the location of the texture to render
    - `blending` whether the texture should have blending applied to it
    - `render_type` the type of rendering to apply to the texture. can be:
        - `static` never moves
        - `dynamic` moves based on the time of day
        - `scaling` moves based on the position away from the player
    - `scale` the scale of the texture
    - `color` the color tint of the texture. You'll also need a `color` object with `r`, `g`, and `b` don't include if
      you do not want a color tint
    - `rotation` the position of the texture in the sky. Takes in `x`, `y`, and `z` rotation values

This will render your dimension with Ad Astra's orbit style (space with a planet that scales as you get closer to it)

You can find the values for Ad Astra's sky
renderers [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/assets/ad_astra/planet_resources/sky_renderers)
