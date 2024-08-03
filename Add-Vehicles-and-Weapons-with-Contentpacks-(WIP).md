If anything is unclear please let me know in the discord so I can update this page!

# The JSON Preset System

Vehicles, weapons, radars, and parts use Minecraft's data system to load their stats. **I'd recommend getting familiar with how modifying/creating custom recipes works with Datapacks in Vanilla Minecraft before going any further.** Similar to how every recipe has a JSON file: every vehicle, weapon, and radar have their own JSON files that can be modified. I call these JSON files presets. 

Presets store all the stats and information that all instances of that preset share. For example: all Alexis Planes use the `alexis_plane_empty.json` preset file to determine their max health, max speed, ext...I recommend exploring the [presets that come with the mod](https://github.com/1whohears/DiamondStarCombat/tree/1.19.2-dev/src/generated/resources/data/dscombat/vehicle) and get accustomed to how these json files are written. 

<summary>Here is a rough map of the folder structure your Datapack could be:</summary>

```
ExamplePackRoot
/data
  /dscombat
    /vehicle
      +alexis_plane.json (modify default preset)
    /radars
      +ar1k.json (modify default preset)
    /weapons
      +20mm.json  (modify default preset)
  /examplepackid
    /vehicle
      +alexis_plane_custom.json
    /radars
      +custom_radar.json
    /weapons
      +custom_weapon.json
```
</details> 

To be continued...