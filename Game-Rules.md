This page is updated for v0.13.0.

A list of custom game rules added by Diamond Star Combat. They are documented in the following format:

`gameRuleName` | TYPE(BOOLEAN/INTEGER/PERCENTAGE) | **DEFAULT_VALUE** | *Description.*

Note: PERCENTAGE is an INTEGER, but see these examples: `100 = %100 = 1`, `29 = %29 = 0.29`, `182 = $182 = 1.82`

# Vehicle

## Physics

`dscombat:planeArcadeMode` | BOOLEAN | **FALSE** | *If true, all planes will use a simple physics mode that is similar to McHeli physics. You won't have to worry about gravity and stalling.*

## Consume

`dscombat:consumeFuel` | BOOLEAN | **TRUE** | *If false, all vehicles will not consume fuel. In other words, false is infinite fuel mode.*

`dscombat:consumeAmmo` | BOOLEAN | **TRUE** | *If false, all vehicles and turrets will not consume ammo. In other words, false is infinite ammo mode.*

`dscombat:consumeFlares` | BOOLEAN | **TRUE** | *If false, all vehicles will not consume flares. In other words, false is infinite flare mode.*

## Cooldown

`dscombat:itemCooldownVehicleFresh` | INTEGER | **0** | *Time in seconds, before a vehicle can be turned into an item, after being spawned. Set to 0 to disable.*

`dscombat:itemCooldownVehicleShoot` | INTEGER | **30** | *Time in seconds, before a vehicle can be turned into an item, after firing a weapon. Set to 0 to disable.*

`dscombat:removeDeadVehiclesTime` | INTEGER | **-1** | *Time in seconds, before a dead vehicle despawns. Use -1 to disable.*

## Damage

`dscombat:vehicleArmorStrengthPercent` | PERCENTAGE | **100** | *Modify how much damage vehicle armor absorbs by percentage.*

`dscombat:explosionDamageVehiclePercent` | PERCENTAGE | **300** | *The percentage of damage from explosions that all vehicles receive.*

`dscombat:bulletDamageVehiclePercent` | PERCENTAGE | **100** | *The percentage of damage from a bullet that all vehicles (except for planes and helicopters) receive.*

`dscombat:bulletDamagePlanePercent` | PERCENTAGE | **100** | *The percentage of damage from a bullet that all planes receive.*

`dscombat:bulletDamageHeliPercent` | PERCENTAGE | **100** | *The percentage of damage from a bullet that all helicopters receive.*

# Player

`dscombat:disableElytraFlying` | BOOLEAN | **FALSE** | *If true, Elytra wings stop working. Doesn't delete the Elytra items, or modify their durability. Just prevents them from working.*

`dscombat:disable3rdPersonVehicle` | BOOLEAN | **FALSE** | *If true, locks players into first person while driving a vehicle.*

`dscombat:dataLinkAlwaysOn` | BOOLEAN | **FALSE** | *If true, radar pings will automatically be shared between team members in different vehicles, and a datalink module won't be needed.*

`dscombat:broadcastMissileHit` | BOOLEAN | **TRUE** | *If true, a missile collide message will appear in chat when a missile hits another player's vehicle. This chat message will be sent to all players unless `broadcastMissileHitTeamOnly` is true.*

`dscombat:broadcastMissileHitTeamOnly` | BOOLEAN | **FALSE** | *If true, a missile collide message will appear in chat when a missile hits another player's vehicle. The message will be sent to team mates only.*

`dscombat:vehicleForcePublicPerm` | BOOLEAN | **FALSE** | *If enabled, all vehicles will be forced into public perm mode.*

`dscombat:canVehicleItemWhileMoving` | BOOLEAN | **FALSE** | *If enabled, players will be allowed to turn their vehicle into an item while moving.*

# Mobs

`dscombat:mobsRideVehicles` | BOOLEAN | **TRUE** | *If true, mobs will be able to ride passenger seats in vehicles.*

`dscombat:mobsUseTurrets` | BOOLEAN | **TRUE** | *If true, some mobs will be able to shoot turrets if they are riding a turret.*

`dscombat:mobsTickRadar` | BOOLEAN | **TRUE** | *If true, mobs will be able to activate the radars in vehicles they ride.*

`dscombat:mobTurretVerticalRange` | INTEGER | **500** | *The maximum vertical range a mob riding a turret could target something from.*

# Blocks

`dscombat:weaponsBreakBlocks` | BOOLEAN | **TRUE** | *If Weapons like bullets can break weak blocks.*

`dscombat:vehicleTrample` | BOOLEAN | **TRUE**| *If enabled, vehicles will be able to trample/break weak blocks/crops.*

# Other

`dscombat:fuelPerOilBlock` | INTEGER | **50** | *How many fuel points are stored in 1 oil block/bucket of oil.*
