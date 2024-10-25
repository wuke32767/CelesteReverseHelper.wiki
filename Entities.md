[chs available](https://github.com/wuke32767/CelesteReverseHelper/wiki/%E5%AE%9E%E4%BD%93)
# Forcey Holdables

Forcey Holdables is a container which can change how many speed player gain when it is thrown. 

It is still not completed, now only eneities inside it at the start of room can be strengthened. 

Notice that it do nothing to entities that not holdable.

# Specific Berry Collect Trigger

Collect berry by type.

# Holdable Refill

A holdable refill. Holdable container + Refill is a little janky, so it's here.

Notice that it will be narrow when holding it, because when it touches wall, It will be squeezed to the bottom of wall, sometimes cause strange things.

# Another Purple Booster

A modified version of Purple Booster (from [Vortex Helper](https://github.com/CommunalHelper/VortexHelper)).

Designed for redirect.

in old concept, it 

> Can be redirected by Portal(or entities that could change player's speed) and Jump Through(This should be a bug, but I don't want to fix. So now it is a feature.).

in new concept, it can conserve speed. both length (abs value) and direction. both initial speed and obtained speed during moving.

(configurable) When it arcs back, it will move in the opposite direction as the player activated it.

# Square Spinner

A square spinner. Not as wide as vanilla one. useless.

# Corner Boost Area

Area for ~~climbjump~~cornerboost. When you are in this area, you can ~~climbjump~~cornerboost, as if there's a wall for cb.

# Dream Toggle

A toggle to enable/disable dream block and dream dash.

trigger version exists. called Dream Dash Inventory Trigger.

# Tileset Dream Block

Dream block, but with different appearance. useless.

Activate cutscene does not exists.

# Dream Block Configurer

Configure the dream block it contains.

Currently can control "Priority" and "Enable".

## High Priority

You can dash into a dream block that blocked by a wall.

## Enable
You can only control dream dash of whole level in vanilla.

This one allows you to "Reverse" some Dream Block, they would be enabled when others is disabled.

Can be Enable, Disable and Reverse.

## Notice

"Enable" is not fully tested. Tested entities:

### works properly:

  -All from [Dream Block Collection](https://gamebanana.com/mods/492359)

  -Some entities can't be controlled by Dream Toggle or other controller with the same functionality, so they can't be controlled by Reversed Dream Block Container. This is not a bug.

### visually incorrect: 

  -(Same thing happens to Dream Toggle and other controller, so it is not a bug.)

  -Cassette Dream Block (Brokemia Helper)

  -Bounce Dream Block (Bounce Helper)

### completely incorrect:

  -Dream Spinner (Isa Grab Bag). might not be supported forever. :sobeline:

Might not work with other controllers that have the same functionality as Dream Toggle.

Special: Dream Tunnel Entry [Communal Helper] that attached to a Dream Block, ANY BUGS about that will be ignored.

# Custom Invisible Barrier

A barrier that would only block (or not block) specific type of entity.

Notice:

Bad in performance.

might not work with some entities.

# Custom Invisible Barrier Fix Controller

Custom Invisible Barrier can't work with some entities, but if you want it, i will add options for it in this controller.

Some vanilla entity also can't work, they will also show up in the controller.

# Dash Forward JumpThru

A modified version of Attached JumpThru. When dashed into, "the dash" will be forwarded to the entities the jumpthru attached to, as if madeline dash into that entity directly. (Sounds like madeline or the entity was moved so madeline could dash into the entity, but that is not true. Nothing was moved to make them collide. That entity was triggered by...The Force.)
 
# Zipline Zipmover

A modified version of ZipLine(from [IsaGrabBag](https://github.com/CommunalHelper/IsaGrabBag)). (A modified version of Zipmover, more precisely. (before i add conserve speed.))

# Safer Fire Ice Barrier

A safer version of Fire/Ice Block. It doesn't kill madeline if it's the first frame madeline touches the block, so you could neutral jump/"neutral stop"/grab jump more easily.

# Enable Trigger

Enable another trigger. Similar to flag system.

Designed to replace flags only used in one room.

# Bumper Seeker

Seeker, but can't kill you.

Even harder to handle than bumper and seeker. For some reason, I decide to release it.

# Dream Dash To And From Flag

Sync Dream Dash Inventory and a flag. Whenever one of them changes, the other will also change.

# Flagged Dream Block Container

Activate and deactivate Dream Block by flag.

These Dream Block will no longer get affected by Dream Dash Inventory.