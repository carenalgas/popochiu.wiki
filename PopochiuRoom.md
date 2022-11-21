![icon_room-x4](https://user-images.githubusercontent.com/4536477/168418693-438b1c42-d480-442d-8569-9adf0d3380a5.png)

# Description

Rooms are the main scenes of each project.

# Properties


## Export

* **script_name** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). The identifier of the room.
* **has_player** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). _Default_ `true`. Indicated to Popochiu if this room should add the Playable Character to its Characters node.
* **hide_gi** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). _Default_ `false`. Use it to hide the graphic interface when in this room. Useful for cutscenes, splash screens and menus.
* **limit_left** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). _Default_ `INF`. Defines the left limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_right** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). _Default_ `INF`. Defines the right limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_top** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). _Default_ `INF`. Defines the top (up) limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_bottom** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). _Default_ `INF`. Defines the bottom (down) limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.

## Public

* **is_current** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). `true` if this is the room in which players are.
* **characters_cfg** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). Stores dictionaries with the info about each PopochiuCharacter position inside the room when it is added to the tree. Used by Popochiu to know where to place, inside the room, the global instances of each character.


## Private

* **_path** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). The points of the created path to follow when the playable character is moving through the room.
* **_moving_character**: [PopochiuCharacter](https://github.com/mapedorr/popochiu/wiki/PopochiuCharacter). The instance of the current character that is moving around the room.
* **_nav_path**: [PopochiuWalkableArea](https://github.com/mapedorr/popochiu/wiki/PopochiuWalkableArea). The active PopochiuWalkableArea that characters can move through.



# Methods


## Virtual

> 🤓 You can take a look on examples of what to do on each of this methods in the [Room](https://github.com/mapedorr/popochiu/wiki/Room) page of Your scripts section.


* **on_room_entered()** _void_

  What happens when Popochiu loads the room. At this point the room is in the tree but it is not visible.

* **on_room_transition_finished()** _void_

  What happens when the room changing transition finishes. At this point the room is visible.

* **on_room_exited()** _void_

  What happens before Popochiu unloads the room. At this point the room is inside the tree but it is not visible, it is not processing, and has no childs in the Characters node.

* **on_entered_from_editor()** _void_

  Not working yet.


## Public

* **exit_room()** _void_

  Called by Popochiu when moving to another room, and before removing this room from the tree. It stops this room' processing, removes the global instances of the characters from it, and calls `on_room_exited()`.

* **add_character(**`chr: PopochiuCharacter`**)** _void_

  Adds a global PopochiuCharacter to the Characters node and connects to their `started_walk_to` and `stoped_walk` signals.

* **remove_character(**`chr: PopochiuCharacter`**)** _void_

  Removes (without destroying it) a global PopochiuCharacter from the Characters node.

* **hide_props()** _void_

  Hides all the nodes inside its Props child.

* **has_character(**`character_name: String`**)** _bool_

  Looks for a PopochiuCharacter inside its Characters child.

* **setup_camera()** _void_

  Called by Popochiu when loading the room to make the camera follow the limits of this room's camera setup.


## Set and get

* **get_point(**`point_name: String`**)** _Vector2_

  _TODO_

* **get_prop(**`prop_name: String`**)** _PopochiuProp_

  _TODO_

* **get_hotspot(**`hotspot_name: String`**)** _PopochiuHotspot_

  _TODO_

* **get_region(**`region_name: String`**)** _PopochiuRegion_

  _TODO_

* **get_walkable_area(**`walkable_area_name: String`**)** _PopochiuWalkableArea_

  _TODO_

* **get_props()** _Array_

  _TODO_

* **get_hotspots()** _Array_

  _TODO_

* **get_regions()** _Array_

  _TODO_

* **get_points()** _Array_

  _TODO_

* **get_walkable_areas()** _Array_

  _TODO_

* **get_active_walkable_area()** _PopochiuWalkableArea_

  _TODO_

* **get_active_walkable_area_name()** _String_

  _TODO_

* **get_characters_count()** _int_

  _TODO_

* **set_is_current(**`value: bool`**)** _void_

  _TODO_

* **set_active_walkable_area(**`walkable_area_name: String`**)** _void_

  _TODO_


## Private

* **_move_along_path(**`distance`**)** _void_

  _TODO_

* **_update_navigation_path(**`character: PopochiuCharacter, start_position: Vector2, end_position: Vector2`**)** _void_

  _TODO_

* **_clear_navigation_path()** _void_

  _TODO_
