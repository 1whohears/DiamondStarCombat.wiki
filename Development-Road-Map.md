The following is not a definitive time line. I may decide to work on stuff in a different order depending on what I feel like. This is just a general outline of in what order I will be working on stuff. If you have a feature idea that is not on this list, that doesn't mean it isn't planned, but feel free to request it in the discord because I have been working on this project for so long there is a chance I forgot about it. 

# Future Releases

## 0.14.1 Finalize 1.20.1 Forge/Fabric Ports

- Any emergency bug fixes. 
- Add some of the easy to add textures and models in the file-submissions channel. Forgive me for not adding some of those for so long. Some of them are more work to add than they seem and it has been challenging for me to decide what is higher priority to work on. Especially in this 1.20.1 development cycle. 
- Release 1.19.2 and 1.20.1 forge/fabric versions. 

## 0.15.0 Debug Tools

- Add a "tac-view" allowing players to record and re-watch an air to air engagement. 
  - It can be watched in a little arena where the player can interact with little replay vehicles and missiles.  
  - When players look at the replay models, stats about their current state will appear. 
- Add a save state system accessible through commands. 
  - One or more player's current position, vehicle, and vehicle stats can be saved and reloaded. 
  - This will allow testing a specific scenario multiple time. 

## 0.15.1 Missile Physics and Balance Changes

By this point I can finally start focusing on adding new features and mechanics. Porting everything to 1.20.1 and fabric was such a tedious nightmare.

- Missile movements follow newton's laws instead of arcade lines 
  - Missiles bleed energy while turning
  - They bleed more energy in denser air
  - When they run out of gas, they are at the mercy of gravity (can only glide for so long)
- Air to ground missiles should follow a ballistic trajectory
- Add chaff. Missile seekers will get confused and inaccurate from chaff. 
- Fox 3 missiles should have a guidance phase and pit-bull phase. 
  - The missile will use the plane's radar for guidance at long ranges
  - When the missile is close enough or the plane turns around and stops tracking the target, it goes into pit-bull mode. This missile will send its own high energy radar pulses which will cause the RWR to scream. 
- There should be a 3rd RWR state so it is clear when the pilot is being scanned, locked, and when missile is pit-bull. 
- Add long range air to ground cruise missiles
- Will make it possible to shoot missiles at missiles
- Allow shooting down missiles with other missiles
- Continue to refine fighter jet physics based on feedback

## 0.15.2 RADAR Overhauls

- Radar pings will be reclassified as detections. There will be a distinction between radar contacts, and a radar lock. 
  - A radar contact is the initial stage of a detection with a scan confidence of zero. 
  - Once a contact's scan confidence reaches a certain threshold, it becomes a lock.  
  - Once a detection becomes a lock, a missile can be fired. 
  - If the a detection is lost at any point, the scan confidence resets to zero. 
  - For level 1 and 2 radars, the pilot will have to click on radar contacts to focus on them to start increasing their scan confidence at a focus rate. 
  - Level 2 and 3 radars can track while scan. All contacts will passively increase their scan confidence at a slower passive rate. 
  - The actual scan confidence increase rate is based on the radar strength, distance and relative radial velocity of the detection object, and the radar reflectivity of the target.
- Multiple air radar types will be added to add more progression mechanics instead of just increasing the range.
  - Level 1: Pulse Radars. Finds targets by reflections. Can't see objects that are close to the ground because targets reflections are washed out by the ground. Very susceptible to jamming because it operates in a narrow band of frequencies. Sends RWR warnings. Can only lock onto one target at a time. 
  - Level 2: Post Doppler Radars. Remembers a previous snapshot of the ground and compares to the current. If anything is moving faster than expected it is marked as a target. This means it CAN see objects that are close to the ground, unless they are moving parallel to the radar (notch), or they are stationary. This weakness could go away at closer ranges. These radars also filter out chaff because they don't move fast enough. Also susceptible to jamming. Sends RWR warnings. Can only lock onto one target at a time. 
  - Level 3: PESA Radars. Has the ability to track while scan. They are much less susceptible to the notch. Have much faster scan times. Still susceptible to jamming, and send RWR warnings.  
  - Level 4: AESA Radars. Can also track while scan. They send out signals at varying wavelengths making them immune to jamming and victim RWRs can't see them. However, once they lock onto something they switch to smaller frequency bands making them susceptible to jamming and send out RWR warnings. 
- Shooting down missiles with missiles will become much more difficult. 

## 0.15.3 Air to Ground Overhauls

- Ground radars tend to cause a lot of clutter when many entities are visible. Those are going to be phased out. 
- All ground missiles will be capable of using multiple targeting modes instead of being based on the missile type. 
  - Pilots can lock onto an entities IR signature. Simply look at an entity for a certain amount of time.
  - Pilots can manually define coordinates in the vehicle menu.
  - Pilots can either click on a targeting waypoint, or select one in the vehicle menu. 
- One missile will uniquely be camera controlled. 
- Add a targeting waypoint controller item. 
  - Players can left click the waypoint controller and one will appear at the block they were looking at. 
  - Players can right click the controller item to rename and share their waypoints. 
  - Waypoints from other mods can be converted to a targeting waypoint. 
- Add more missile war heads. Drill head to dig underground more, cluster bomb, "tactical" nuclear. 

## 0.16.0 Vertical Takeoff and Landing Planes

- Add F35-B
- Add Harrier
- Fuck it F-22

## 0.16.1 More Toys

- Add drones. The controlling player will be invisible and ride the drone. But a voodoo doll fake player entity will sit in the drone controller seat. This allows the drone/player to load chunks and fly far away even if the control station is unloaded. 
  - When that voodoo entity takes damage the player will take damage. When that entity dies the player will be teleported back to the control seat and die. 
- Under seat turret camera for helicopters. 
- Add fuel truck. 
- Add chest like block entity that auto refills nearby vehicle weapons based on available supply.
- Add a gas station block. 
- Gun turrets should overheat/accuracy decreases when spammed. 
- Anti tank/personnel mines.

# Planned but Not Scheduled

## Drive Physics Rework

- Improve tank physics 
  - Add effective armor angles for tanks
- Improve car physics 
  - Make accelerating/turning feel more like GTA
  - Add a drifting mechanic
- Tilt vehicles from ground steepness
- If driving too fast, leave the ground

## Boat/Sub Physics Improvements

- Improve boat physics
- Improve submarine physics

## Custom Hit-Boxes Take 2

- Entities fall off of vehicles when chunks load due to entity loading order inconsistencies.
- Client server desyncs cause entities to fall off vehicle hitbox during turns 
  - Need to pick a controller player who client determines where the entities are positioned on the hit-box
- Finish adding custom hit-boxes to all vehicles

## Survival Changes

- Overhaul all recipes to be more survival friendly. 
- Overhaul villager trades to be less OP.
- Use Google's hanger/dock/factory Models. These structures can auto build vehicles in have certain weapon/part configurations if given the proper supplies. Could require villagers to work the factories. 
- Improve how keybinds are displayed/overlayed. 
- Implement some form of an in game tutorial to help with the learning curve. 

## Particle/Sound System Upgrades

- Rework particle system. Make them less distracting and easier to see through.
- Add the following new particle types:
  - Helicopter takeoff wind particles
  - Turret nose shoot particles
  - Contrails shouldn't start directly behind the jet engine. A10 shouldn't have afterburner particles
  - Add streak particles to tips of wings
  - Vehicle sliding/drifting particles/sounds.
  - Sonic boom particles.
- Distant explosion sounds
- Shell flyby/impact sounds. Different vehicle impact sounds depending on vehicle type
- Improve weapon shoot and missile fly sounds.
- Change fired bullet model and added tracer rounds.
- Make it easier to configure mod sound volume. 
- Visually display damage textures on vehicles (bullet holes, scratches)
- Hitbox parts like wings should visually fall off when destroyed. 
- Add environmental texture layers based on biome (muddy, snowy, sandy).

## Vehicle AI

- Will start with AI car/tank control. 
- Then AI helicopters. 
- Then AI planes. 
- Will start with a basic "calling in an air strike" system with drones.
- AI planes will have a similar outside render distance system to missiles. When they are in unloaded chunks they will be simulated entities.  
  - If Render Distant Players is installed, they will still be visible. 
- AI pilots will start out by only being added by commands. But in the future pillagers will learn to fly and do random air raids in survival. This will probably be an addon mod if you don't want to deal with this in your world. 