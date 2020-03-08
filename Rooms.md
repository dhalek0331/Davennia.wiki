**Properties**:
- short desc
- long desc
- ambient_light
- current_light - calculated for commands that require light
- creator (should be set by dig command)

**Implementation**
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
