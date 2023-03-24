# Why is Flying Difficult in this Mod?

Most other plane mods I've seen use simple physics. Planes may just accelerate in the direction of the nose like in MCHeli for example. There's nothing wrong with this of course. At the end of the day, if all players want is fly in the air then why make that process needlessly complicated. 

However, I believe some issues arise when simple plane movement is combined with PvP. For example: a lot of plane fights in MCHeli resulted in 2 planes doing circles around each other until someone got bored. This happens if both planes have the same turn rate. But if they aren't the same, whoever has the higher turn rate wins. The simple physics leave little room for complexity or creativity which are necessary in competition. 

By making the flight physics more complex, yes it's harder, but once you learn how to stay in the air you have a lot more room for self expression. I also find flying to be more satisfying this way. Another layer of skill is added. A plane fight between 2 beginners may just be who doesn't self destruct crash first. But eventually they'll be good enough to fight without crashing and the physics will be part of their competitive calculations. For example: in this mod really tight turns lead to loss in altitude. Players may try to get their plane's nose on their their opponent quickly, but they will loose altitude and have less room to turn in the future. Also, a player with an altitude advantage could make a tight turn knowing their opponent is close to the ground and can't turn around as quickly. This is just the tip of the iceberg. Can't wait to develop the meta with y'all!

# Flight Physics Explained

I will first explain some basic flight physics theories used in real life. I will then explain some of how these theories were mimicked in my mod. Armed with this knowledge, it will be a lot easier to understand how to perform basic maneuvers like turning. 

## Gaining Knowledge

### Motion

Lets start really simple. When examining the motion of an object we measure it's Position, Velocity, and Acceleration. Every Minecraft Entity has an x, y, and z position parameter that can be changed easily. Position is measured in blocks. Additionally, every Entity has an x, y, and z velocity parameter measured in Meters per Tick. Every Entity will "Tick" 20 times per second. So an Entity with Velocity.x = 1 will have Position.x = 20 after 1 second. Entities do not have a parameter analogous to Acceleration. However, Acceleration can be achieved by adding some value to the Velocity parameter every tick. So if Acceleration.x = 1, Velocity.x = 20 and Position.x = 100 after 1 second.

Note that even if this Entity's Acceleration.x is set to zero, it's Velocity.x will remain 20 and it will not change until a negative Acceleration is applied. 

### Forces

Newton's 2nd Law States (The Sum of the Forces on an Object) = (Object's Mass) * (Object's Acceleration) this is simplified to SF = M * A. To know how the plane entity will move we want the Acceleration A = SF / M. Vanilla Minecraft Entities have no parameter for Forces. So I added one. I arbitrarily defined the Mass of each plane entity, and made equations to determine SF at each tick.  

### Plane Forces

You may have already seen those diagrams showing the forces on a plane: Weight, Lift, Thrust, and Drag. These are the 4 forces added together to make SF in my mod. 

### Angle of Attack

## Knowledge Applied

### Turning

### Stall Recovery

### Landing