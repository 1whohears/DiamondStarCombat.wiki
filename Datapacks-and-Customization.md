*This page isn't finished yet.*

# Modify Presets with Datapacks

## Basic Concepts

Vehicles, weapons, and radars use Minecraft's data system to load their stats. **I'd recommend at least getting familiar with how modifying/creating custom recipes works with Datapacks in Vanilla Minecraft before going any further.** Similar to how every recipe has a JSON file: every vehicle, weapon, and radar have their own JSON files that can be modified. I call these JSON files presets. I highly recommend looking at the [presets that come with the mod!](https://github.com/1whohears/DiamondStarCombat/tree/1.19.2/src/generated/resources/data/dscombat) Additionally, you can create your own presets by creating new JSON files.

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

The following will be specific details on how each preset type works. I may not explain every setting inside a preset as many of them are self explanatory. Please check a default preset of the same type to make sure you have everything. 

Settings in the JSON files will be explained via this format: **setting_name:** *Description*

**presetId:** **

## Aircraft

Aircraft/Vehicle presets are applied to brand new vehicles. You can tell a vehicle item is new if it doesn't have the enchanted effect. New vehicles will copy the preset data associated with it's preset name. A vehicle will normally only do this once in its lifetime. Even if the world reloads. This means that even if a preset gets changed, all vehicles that spawned with the old version of the preset will **NOT** change.

**aircraft_type**: **

**dyecolor**: **

**textures:** **

**is_craftable:** **

**ingredients:** **

**slots:** **

**stealth:** **

## Weapons

## Radar

# Modify NBT With Commands