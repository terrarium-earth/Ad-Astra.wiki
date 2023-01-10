Ad Astra allows you to add custom planets through a datapack and resource pack. The datapack contains all the logical
information, such as the dimension and planet information such as gravity and oxygen. While the resource pack contains all the
visuals such as planet sky rendering and the display in the planet selection screen. You'll need both if you want a
fully-functioning addon.

To start with the datapack, create a new folder with a file called `pack.mcmeta` in it. Paste the
following

```json
{
  "pack": {
    "description": "my datapack description",
    "pack_format": 10
  }
}
```

For the resourcepack, create another folder with a `pack.mcmeta` in it. Paste the
following

```json
{
  "pack": {
    "description": "my resourcepack description",
    "pack_format": 9
  }
}
```