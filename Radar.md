Last updated for v0.6.0

# General Use

Radars are mainly used to find possible target entities for you to shoot with entity tracking missiles. Entities that your radar finds are shown on the radar display in the bottom left, and get a cube drawn around the actual world position of the entity. I call these "Pings." You can left click these pings to highlight them in red. The ping's distance from you and Y coordinate will be displayed above the radar screen in red. Entity Guided Missiles will target that ping.

With a few exceptions, radars can't see through blocks, but they can see entities beyond the player's render distance. Checking every position between the radar and the ping for a block at long distances causes serious performance issues. Thus radars only check the last 200 blocks to see if the view is blocked. This means if there is a wall before these last 200 blocks, the radar will still see the entity. 200 blocks is outside of a 12 chunk render distance so this won't effect game play most of the time. Small price to pay for performance.

If you don't want your radar to be cluttered with a bunch of mobs, you can press the Radar Mode key (O by default) to toggle between All and Players only. Your radar will only display players and the vehicles players are riding. 

# Radar Types

*Admittedly the radar names are a but confusing. I will try to make is less confusing in the future. Maybe some lore for radar items.*

The radar item names follow a somewhat simple naming convention: `Type`-`Range`

**AR** = Air Radar  
**GR** = Ground Radar  
**WR** = Water Radar  
**GPR** = Ground Penetrating Radar  

*__Examples:__ `AR-2k` is an Air Radar with a maximum range of 2000 blocks. `GR-400` is a ground radar with a maximum range of 400 blocks.*

**Air Radars** only scan for entities that are airborne. They only look for players and other aircraft. They also have a field of view and can only see entities in front of the host vehicle. 

**Ground Radars** scan for entities that are on the ground or surface of water. They can also track players that are sprint jumping. They have a 360 degree field of view and are able to see entities in all directions. They can track Players, Vehicles, and Mobs. 

**Water Radars** scan for entities in water. Similar to Air Radars where they only look for players and vehicles. They have a 360 degree field of view.

**Ground Penetrating Radars** can see grounded entities through a certain number of blocks. The naming convention is a little different as the second number is how many blocks can they see through. Entity guided missiles will miss because they can't see through blocks. 

# Radar Warning Receiver (RWR)

If another vehicle tracks your vehicle with their radar, a yellow W will appear on your radar screen showing where that radar ping is coming from. You will receive a similar warning for an incoming Entity Tracking missile, but as a red M. Warning sounds will also play. Note that you won't get a warning for IR Missiles. 

Real life lore not important: *This is modeled of real life missile defense systems. Radar is just sending out radio waves and interpreting the signals that bounce of targets and come back. Fighter jets are dotted with little sensors that try to detect enemy radar radio waves. This allows the pilot to know if someone else is tracking them. Active Tracking Missiles send different kinds of radio waves allowing the pilot to distinguish between a possible friendly and a definitely hostile signal source. This doesn't work for IR missiles because they don't emit any radio waves. They simply look for heat signatures emitted by other objects.*