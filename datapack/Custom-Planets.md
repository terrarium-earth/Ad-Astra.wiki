This example will teach you how to add a custom planet.

First, you'll need to create a few folders.

1. Create a folder called `data`
2. Inside of that, create a folder with the id of your datapack, In this example, it's `my_id`
3. Inside of that, create a folder called `planet_data`
4. Inside of that, create a folder called `planets`
5. Inside of that, create a json file with the name of the dimension. In this example, the planet will be
   called `my_dimension`

Your datapack structure should now look like this:

```
addon-datapack/pack.mcmeta
addon-datapack/data/my_id/planet_data/planets/my_dimension.json
```

In your planet json file, paste this:

```json
{
  "translation": "gui.my_id.text.my_dimension",
  "galaxy": "ad_astra:milky_way",
  "solar_system": "ad_astra:solar_system",
  "world": "my_id:my_dimension",
  "orbit_world": "my_id:my_dimension_orbit",
  "rocket_tier": 1,
  "gravity": 9.806,
  "has_atmosphere": true,
  "days_in_year": 365,
  "temperature": 15,
  "solar_power": 13,
  "orbit_solar_power": 15,
  "has_oxygen": true,
  "button_color": "green"
}
```

- `translation` the name that will appear on the button in the planet selection screen.
- `galaxy` the id of the galaxy the planet will be in.
- `solar_system` the id of the solar system the planet will be in.
- `world` the id of the planet. If it's a dimension from another mod, you can use the id of that dimension too. For
  example `twilightforest:twilight_forest`
- `orbit_world` the id of the orbit dimension.
- `rocket_tier` the tier of rocket required to go to the planet.
- `gravity` the gravity of the planet.
- `has_atmosphere` if the planet has an atmosphere (Adds wind ambience).
- `days_in_year` Displays in the planet selection screen.
- `temperature` Anything below `-60` will freeze the player without a space suit while anything above `70` will burn the
  player without a netherite space suit. Also displays the temperature in the planet selection screen.
- `solar_power` The amount of energy per tick a solar panel will generate.
- `orbit_solar_power` The amount of energy per tick a solar panel will generate in orbit.
- `has_oxygen` If the planet has oxygen.
- `button_color` The color of the button in the planet selection screen.

You can find the values for Ad Astra's
planets [here](https://github.com/terrarium-earth/Ad-Astra/tree/1.19/common/src/main/resources/data/ad_astra/planet_data/planets)