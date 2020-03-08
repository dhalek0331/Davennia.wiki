## Properties:
- short desc
- long desc
- ambient_light
- current_light - calculated for commands that require light
- creator (should be set by dig command)

## Implementation
- lake_front.tags.add("chicago", category="zone")
  - _@tag lake_front = chicago : zone_
- lake_front.tags.add("dave", category="creator") _- do this one automatically via bulider cmds_
- big_sword.tags.add("chicago", category="zone)

**Searching**
_import evennia_ --
_rooms = evennia.search_tag("chicago", category="zone")_


**Using zone inherit**
- make it possible for builder to generate a zone template
- template is what sets approver/etc
- can then just set properties for zone template
- _need to make the rest of the rooms inherit it though_

## Wilderness Rooms
- This will encompass large areas of the game that can't be written manually
- Gathering will be done in these areas
- Between underwater skills (breathe water spells, potions, some kind of scuba?) and climbing can reach every room in game
- Rely on visibility, light settings to see if you can see next x rooms away
- Pathing mobs
  - animals (for skinning, trapping)
  - maybe bandits and whatnot
  - pathing will be handled by a central daemon and rooms shouldn't have to be loaded
  - stuff laying on ground will be collected by scavengers and sold to nearby villages
- only one real room for every toon, which merge when they are in same room
- 1 room system so only a few have to be loaded
- lots of hidden spots - caves and whatnot
- movement speed based on celerity (stat), skills, and terrain