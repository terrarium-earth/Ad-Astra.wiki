You'll likely want to create the orbit dimension for your planet.

Create a folder in the `my_id` folder called `dimension` and inside that, create a json file
called `my_dimension_orbit.json`

```json
{
  "type": "ad_astra:my_dimension_orbit",
  "generator": {
    "type": "minecraft:noise",
    "settings": "ad_astra:orbit",
    "biome_source": {
      "type": "minecraft:fixed",
      "biome": "ad_astra:orbit"
    }
  }
}
```

You can find the values for Ad Astra's
dimensions [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/data/ad_astra/dimension)

Create another folder in the `my_id` folder called `dimension_type` and inside that, create a json file
called `my_dimension_orbit.json`

```json
{
  "ultrawarm": false,
  "natural": true,
  "piglin_safe": false,
  "respawn_anchor_works": false,
  "bed_works": true,
  "has_raids": false,
  "has_skylight": true,
  "has_ceiling": false,
  "coordinate_scale": 1,
  "ambient_light": 0,
  "logical_height": 256,
  "infiniburn": "#minecraft:infiniburn_overworld",
  "min_y": 0,
  "height": 256,
  "effects": "ad_astra:my_dimension_orbit",
  "monster_spawn_block_light_limit": 0,
  "monster_spawn_light_level": {
    "type": "minecraft:uniform",
    "value": {
      "min_inclusive": 0,
      "max_inclusive": 7
    }
  }
}
```

This will create a void dimension that will teleport you to the planet when you fall into the void.

This tutorial will not go into how to make a custom planet dimension as it requires knowledge of worldgen. However you
can copy the dimension and dimension type of one of the planets.

You can find the values for Ad Astra's dimension
types [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/data/ad_astra/dimension_type)
