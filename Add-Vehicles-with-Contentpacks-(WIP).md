If anything is unclear please let me know in the discord so I can update this page!

# The JSON Preset System

Vehicles, weapons, radars, and parts use Minecraft's data system to load their stats. **I'd recommend getting familiar with how modifying/creating custom recipes works with Datapacks in Vanilla Minecraft before going any further.** Similar to how every recipe has a JSON file: every vehicle, weapon, and radar have their own JSON files that can be modified. I call these JSON files presets. 

Presets store all the stats and information that all instances of that preset share. For example: all Alexis Planes use the `alexis_plane_empty.json` preset file to determine their max health, max speed, ext...I recommend exploring the [presets that come with the mod](https://github.com/1whohears/DiamondStarCombat/tree/1.19.2-dev/src/generated/resources/data/dscombat/vehicle) and get accustomed to how these json files are written. 

## Datapack Basics

One can create preset json files and put them in a datapack to modify and create custom vehicles, weapons, and vehicle part items. Below will be detailed explanations of how to create each. (Here is an example content pack)
<details> 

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

## Preset Super Types

Blah blah blah

## Preset JSON File Structure

JSON parameters will be documented in the following format hence forth:

`parameter_name` | Value Type | **default_value** | *description*

Every preset file can have these parameters:

`presetId` | STRING | **REQUIRED** | *MUST BE UNIQUE AND EQUAL TO THE JSON FILE NAME.*

`presetType` | STRING | **REQUIRED** | *Determines what kind of stats the preset should have. 
Can determine if the preset is a plane or a boat for example. Scroll down to see each preset super type's available preset types.*
<details> 

<summary>Example generic preset file `example_preset.json`:</summary>

```
{
    "presetId": "example_preset",
    "presetType": "example_type"
}
```
</details> 

`displayName` | STRING | **preset.[`namespace`].[`presetId`]** | *Optionally set a custom translatable lang key.*

`copyId` | STRING | **OPTIONAL** | *Inherit all the stats from the preset with this id. Scroll down for more info.*

### Preset Inheritance 

The `copyId` parameter allows a preset inherit all the stats from the preset with that id. This lets you make multiple presets with similar stats without copying and pasting the same file multiple times. One can also "override" parent stats in the child preset. Additionally, one can make the inheritance tree as long as they want. 
<details>

<summary>Note the 3 example presets `dog.json`, `fast_dog.json`, and `lazy_dog.json`: </summary>

```
{
    "presetId": "dog",
    "presetType": "animal",
    "health": 100,
    "mass": 100,
    "speed": 4
}
{
    "presetId": "fast_dog",
    "presetType": "animal",
    "copyId": "dog",
    "mass": 60,
    "speed": 10
}
{
    "presetId": "lazy_dog",
    "presetType": "animal",
    "copyId": "fast_dog",
    "speed": 2
}
```

Notice that `presetId` and `presetType` still must be defined in all examples. Because `fast_dog` copies `dog`, both presets have a health stat of 100. However, `fast_dog` overrides the speed stat. Thus, `fast_dog` has a speed of 10, and `dog` has a speed of 4. `lazy_dog` has the same mass of `fast_dog`, but not the same speed. 
</details> 

# Vehicles

WIP

## Data

## Assets

# Weapons

WIP

# Radars

WIP

# Parts

WIP

# Ingredients

WIP