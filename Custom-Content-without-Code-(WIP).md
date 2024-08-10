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

As seen in the datapack folder structure above, there are a few folders where presets are stored. This is so presets can be organized by what I call Super Types. Each Super Type has a list of Preset Types associated with it. For example presets in Super Type `vehicle` can be cars, planes, helicopters...ext and presets in Super Type `weapons` can be bullets, missiles, bombs, ext...

- Vehicle presets -> `vehicle` folder
- Weapon presets -> `weapons` folder
- Part Item presets -> `parts` folder
- Radar presets -> `radars` folder
- Stat Graph presets -> `stat_graph` folder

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

Vehicle presets are the most technical presets to design as you'd expect. If your goal is to make a custom vehicle, you are going to need to create a vehicle preset within a datapack, and then create several assets and make sure they are all in the right folders. I will document every parameter within the json files, and every asset you will need to make your dream custom vehicle operational. This information will also be useful if you merely want to modify some of the vehicles that are in the base mod. 

## Data

The following is an explanation of all the preset parameters that are unique to vehicles.

### Available Preset Types (`presetType`)

- `plane`
- `helicopter`
- `car`
- `boat`
- `submarine`

For vehicles the `presetType` determines the entity type that is used to summon the vehicle. Each vehicle entity has different physics and stats. For example boats run additional physics calculations for buoyancy that other entities don't. 

### General Conventions

Preset Inheritance is used a lot in vehicles. Each vehicle has a base/root preset which is called `empty`. The health, armor, movement stats, available part slots, hitboxes, recipe ingredients, ext are all defined in the empty preset. But the empty preset has no engine, no fuel tanks, no weapons, ext. Then there is an `unarmed` preset which puts the `empty` preset id in `copyId` and adds engines and fuel tanks but no weapons. See `slots` for how this is done. This is typically the preset that gets crafted in the vehicle crafting workbench. Then there is the "default" preset which uses the `unarmed` preset id as its `copyId` and adds weapons. The unarmed and default presets all share the same stats, hitboxes, and sounds. But they have different weapon load outs. 

### Full Parameter List (WIP)

`is_craftable` | BOOLEAN | **FALSE** | *If true, this preset will appear in the Vehicle Workbench. See `ingredients`. This parameter ignores preset inheritance.*

`item` | STRING | **REQUIRED** | **

`landing_gear` | BOOLEAN | **FALSE** | **

`health` | NUMBER | **0** | **

`armor` | NUMBER | **0** | **

`stats` | JSON_OBJECT | **REQUIRED** | *Where a lot of general stats used by all vehicles are stored.*
- `assetId` | STRING | `presetId` | **
- `max_health` | NUMBER | **10** | **
- `max_speed` | NUMBER | **0.1** | **
- `mass` | NUMBER | **1000** | **
- `stealth` | NUMBER | **1** | **
- `cross_sec_area` | NUMBER | **10** | **
- `idleheat` | NUMBER | **10** | **
- `base_armor` | NUMBER | **0** | **
- `armor_damage_threshold` | NUMBER | **0** | **
- `armor_damage_absorbtion` | NUMBER | **0** | **
- `throttleup` | NUMBER | **0.01** | **
- `throttledown` | NUMBER | **0.01** | **
- `negativeThrottle` | NUMBER | **0** | **
- `turn_radius` | NUMBER | **100** | **
- `maxroll` | NUMBER | **0** | **
- `maxpitch` | NUMBER | **0** | **
- `maxyaw` | NUMBER | **0** | **
- `torqueroll` | NUMBER | **0** | **
- `torquepitch` | NUMBER | **0** | **
- `torqueyaw` | NUMBER | **0** | **
- `inertiaroll` | NUMBER | **4** | **
- `inertiapitch` | NUMBER | **4** | **
- `inertiayaw` | NUMBER | **4** | **
- `crashExplosionRadius` | NUMBER | **0** | **
- `cameraDistance` | NUMBER | **4** | **
- `rootHitboxNoCollide` | BOOLEAN| **FALSE** | **
- `mastType` | ENUM | **NONE** | **
- `entity_size_xz` | NUMBER | **4** | **
- `entity_size_y` | NUMBER | **4** | **
- `groundXTilt` | NUMBER | **0** | **
- `hitboxes_control_pitch` | STRING_ARRAY | **OPTIONAL** | **
- `hitboxes_control_yaw` | STRING_ARRAY | **OPTIONAL**| **
- `hitboxes_control_roll` | STRING_ARRAY | **OPTIONAL**| **
- `plane` | JSON_OBJECT | **REQUIRED FOR PLANES** | **
  - `flapsAOABias` | NUMBER | **8** | **
  - `canAimDown` | BOOLEAN | **FALSE** | **
  - `wing_area` | NUMBER | **10** | **
  - `fuselage_lift_area` | NUMBER | **0** | **
  - `wing_lift_k_graph` | STRING | **fuselage** | **
  - `fuselage_lift_k_graph` | STRING | **fuselage** | **
  - `wing_lift_hitbox_names` | STRING_ARRAY | **OPTIONAL** | **
- `heli` | JSON_OBJECT | **REQUIRED FOR HELICOPTERS** | **
  - `heliLiftFactor` | NUMBER | **1** | **
  - `alwaysLandingGear` | BOOLEAN | **FALSE** | **
- `car` | JSON_OBJECT | **REQUIRED FOR CARS** | **
  - `isTank` | BOOLEAN | **FALSE** | **

`slots` | JSON_OBJECT_ARRAY | **REQUIRED** | **
- `name` | STRING | **REQUIRED** | **
- `slot_type` | STRING | **REQUIRED** | **
- `slot_posx` | NUMBER | **0** | **
- `slot_posy` | NUMBER | **0** | **
- `slot_posz` | NUMBER | **0** | **
- `zRot` | NUMBER | **0** | **
- `locked` | BOOLEAN | **FALSE** | **
- `onlyCompatPart` | STRING | **OPTIONAL** | **
- `linkedHitbox` | STRING | **OPTIONAL** | **
- `data` | JSON_OBJECT | **OPTIONAL** | **
  - `itemid` | STRING | **REQUIRED?** | **
  - `part` | STRING | **REQUIRED?** | **
  - `filled` | BOOLEAN | **FALSE** | **
  - `param` | STRING | **OPTIONAL** | **

`hitboxes` | JSON_OBJECT_ARRAY | **OPTIONAL** | **
- `name` | STRING | **REQUIRED** | **
- `size` | VEC3 | **REQUIRED** | **
- `rel_pos` | VEC3 | **REQUIRED** | **
- `max_health` | NUMBER | **REQUIRED** | **
- `max_armor` | NUMBER | **0** | **
- `remove_on_destroy` | BOOLEAN | **FALSE** | **
- `damage_parts` | BOOLEAN | **FALSE** | **
- `damage_root` | BOOLEAN | **FALSE** | **

`ingredients` | JSON_OBJECT_ARRAY | **OPTIONAL** | **
- `num` | INTEGER | **REQUIRED** | **
- `item` | STRING | **REQUIRED?** | **
- `tag` | STRING | **REQUIRED?** | **

`textures` | JSON_OBJECT | **OPTIONAL** | **
- `baseTextureVariants` | INTEGER | **1** | **
- `textureLayers` | INTEGER | **0** | **

`paintjob_color` | INTEGER | **0** | **

`after_burner_smoke` | JSON_OBJECT_ARRAY | **OPTIONAL** | **
- `pos` | VEC3 | **REQUIRED** | **

`sounds` | JSON_OBJECT | **REQUIRED** | **
- `passengerSoundPack` | STRING | **no_voice** | **
- `loopSoundType` | STRING | **basic** | **

## Assets

# Weapons

WIP

# Radars

WIP

# Parts

WIP

# Ingredients

WIP