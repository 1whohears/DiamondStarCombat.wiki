All Aircraft, Weapon, and Radar presets can be modified via Datapacks. One can also add their own custom presets. The following will be specific details on how each preset type works. I highly recommend looking at the [presets that come with the mod!](https://github.com/1whohears/DiamondStarCombat/tree/1.19.2/src/generated/resources/data/dscombat)

Here is a rough map of the folder structure your Datapack should be:
```
ExamplePackRoot
/data
  /dscombat
    /aircraft
      +alexis_plane.json (modify default preset)
    /radars
      +ar1k.json (modify default preset)
    /weapons
      +20mm.json  (modify default preset)
  /examplepackid
    /aircraft
      +alexis_plane_custom.json
    /radars
      +custom_radar.json
    /weapons
      +custom_weapon.json
```

Whether you are modifying or creating a custom preset I recommend copying and pasting an example preset from the mod into your Datapack and modify that data. This is too ensure all the needed data is in the preset. The preset may not work if values are missing. 

# Aircraft

# Weapons

# Radar