## Right Now:


## Clickable Links with Context Menus
* See: [Clickable Links](https://github.com/dhalek0331/Davennia/wiki/Clickable-Links)
* right-click for context menu is the tricky part.
* Web client (js?)
* Mudlet, Mushclient, TinTin are the clients to support
* test command for clickable links
  - |lc |lt |le
  - put command into those automatically
  - probably do exits with this first
  - left-click go in a direction, right-click to look in that dir?
* implement right-click
  - context menu OR just use as targeting?

## Issues:
* ~~goto puts you in inventory~~
* ex doesn't ex far objects, should check players first?
* bunch of commands work that way, should work remotely but that's only via dbref
* tell bill=hi is bad syntax
* if your inventory (a player or npc) says something you should see it, maybe if someone in env as well
  - possible fix: find if there's already a tell_room or tell_inventory() method if not make it
* names should be have a correct capitalization available to them. save it as an attribute or something
  - maybe an alias (all lower case)
  - and then let them set their preferred capitalization (deShawn, DeShawn)
  - break their kneecaps irl if they get stupid with it.  DeShAwNDeSanTiAGo and etc

## General
* Get a start on
  - Ability to turn off color
  - Remap colors 
  - Links
    - urls
    - Details - left click shows
    - Living - left click looks at them
    - Living - right click targets them
    - Corpse - left click looks at
    - Corpse - right click targets 
    - items - left looks at
    - items - right gets, or maybe attempts to use? show context menu on right
    - verbs - left executes
    - verbs - right brings up help file
    - verbs (dirs) - left executes
    - verbs (dirs) - right looks in that direction
    - items - looking at them should give verbs usable, click (which?) will use the item
    - SEARCH - how to implement? maybe special drop down menu for search, climb, dig, etc
* Create a builder web page
  - This page will have all the builder commands to make an item/room
  - Just add to it as I go through the commands
  - Ability to save the item to a script 
  - Zone
  - Area
* Command tracking
  - Lump all exit commands under movement
  - track eval of each
  - Down the road can crunch and display data

_______________________________________________

**Commands**:
  - ~~_Details_ command (from tutorialworld)~~
  - _Describe me_ (or set desc/description?)
  - _Set color off_ option (completely, map colors later)
  - Make sure _look_ highlights details
  - _set_ command (figure it out at any rate)
  - ~~_builder_ command (b)~~
  - switch builder commands to using @ as a preface
  - _@name object=New name_ vs _set/name object=New name_

**Room**- get the room inherit going
  - Decide on if I'm going to remove exit objects and make them room attributes
  - Figure out the attributes I need
  - Light - ambient light in room, then query contents and set a room var with that. 

**Web Client** - make a builder page
- Zone
- Coords?
- Properties
- Short
- Long
- Details
- Ambient light
- Visibility?

**Profanity Filter** - for the faint of heart
- Either censor words out
- or substitute (fudge, fork, flippin' etc)

## PRs
* Teleport (go to location, not inventory of characters)