![icon_room-x4](https://user-images.githubusercontent.com/4536477/168418693-438b1c42-d480-442d-8569-9adf0d3380a5.png)

# Description

Inherits from [YSort](https://docs.godotengine.org/en/stable/classes/class_ysort.html).

Rooms are the scenes in Popochiu. They can have: Walkable areas, Props, Hotspots, Regions and Points. Characters can move through them and interact with their Props and Hotspots. Regions can be used to trigger methods when a character enters or leaves.



# Properties

## Export

* **has_player** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `true`. Indicates Popochiu if this room should add the Player-controlled Character to its Characters node.
* **hide_gi** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Use it to hide the graphic interface when in this room. Useful for cutscenes, splash screens and menus.
* **limit_bottom** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). *Default* `INF`. Defines the bottom (down) limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_left** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). *Default* `INF`. Defines the left limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_right** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). *Default* `INF`. Defines the right limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_top** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). *Default* `INF`. Defines the top (up) limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **script_name** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). The identifier of the room used in scripts.

## Public

* **characters_cfg** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). Stores dictionaries with the info about each PopochiuCharacter position inside the room when it is added to the tree. Used by Popochiu to know where to place, inside the room, the global instances of each character.
* **is_current** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). `true` if this is the room in which players are.

## Private

* **_moving_character** [PopochiuCharacter](https://github.com/mapedorr/popochiu/wiki/PopochiuCharacter). The instance of the current character that is moving around the room.
* **_nav_path** [PopochiuWalkableArea](https://github.com/mapedorr/popochiu/wiki/PopochiuWalkableArea). The active PopochiuWalkableArea that characters can move through.
* **_path** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). The points of the created path to follow when the player-controlled character is moving through the room.



# Methods

## Virtual

> 🍑 You can take a look on examples of what to do on each of this methods in the [Room](https://github.com/mapedorr/popochiu/wiki/Room) page of Your scripts section.


* **on_room_entered()** *void*

  What happens when Popochiu loads the room. At this point the room is in the tree but it is not visible.

* **on_entered_from_editor()** *void*

  Not working yet.

* **on_room_exited()** *void*

  What happens before Popochiu unloads the room. At this point the room is inside the tree but it is not visible, it is not processing, and has no childs in the Characters node.

* **on_room_transition_finished()** *void*

  What happens when the room changing transition finishes. At this point the room is visible.

## Public

* **add_character(** [PopochiuCharacter](./PopochiuCharacter) `chr` **)** *void*

  Adds a global PopochiuCharacter to the Characters node and connects to their `started_walk_to` and `stoped_walk` signals.

* **exit_room()** *void*

  Called by Popochiu when moving to another room, and before removing this room from the tree. It stops this room' processing, removes the global instances of the characters from it, and calls `on_room_exited()`.

* **has_character(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `character_name` **)** *bool*

  Looks for a PopochiuCharacter inside its Characters child.

* **hide_props()** *void*

  Hides all the nodes inside its Props child.

* **remove_character(** [PopochiuCharacter](./PopochiuCharacter) `chr` **)** *void*

  Removes (without destroying it) a global PopochiuCharacter from the Characters node.

* **setup_camera()** *void*

  Called by Popochiu when loading the room to make the camera follow the limits of this room's camera setup.

## Set and get

* **get_active_walkable_area()** *[PopochiuWalkableArea](./PopochiuWalkableArea)*

  Returns the active [PopochiuWalkableArea](./PopochiuWalkableArea). That is the one that characters are currently able to navigate.

* **get_active_walkable_area_name()** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*

  Returns the `name` of the active [PopochiuWalkableArea](./PopochiuWalkableArea).

* **get_characters_count()** *int*

  Returns the number of childs inside the `$Characters` node.

* **get_hotspot(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `hotspot_name` **)** *[PopochiuHotspot](./PopochiuHotspot)*

  Returns the [PopochiuHotspot](./PopochiuHotspot) inside the *"hotspots"* group which `script_name` matches `hotspot_name`.

* **get_hotspots()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuHotspots](./PopochiuHotspot) inside the *"hotspots"* group.

* **get_point(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `point_name` **)** *[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)*

  Returns the global position of the [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) node inside `$Points` which `name` is equal to `point_name`. Returns `Vector2D.ZERO` if the node doesn't exists.

* **get_points()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) inside the `$Points` child.

* **get_prop(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `prop_name` **)** *[PopochiuProp](./PopochiuProp)*

  Returns the [PopochiuProp](./PopochiuProp) inside the *"props"* group which `script_name` matches `prop_name`.

* **get_props()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuProps](./PopochiuProp) inside the *"props"* group.

* **get_region(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `region_name` **)** *[PopochiuRegion](./PopochiuRegion)*

  Returns the [PopochiuRegion](./PopochiuRegion) inside the *"regions"* group which `script_name` matches `region_name`.

* **get_regions()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuRegions](./PopochiuRegion) inside the *"regions"* group.

* **get_walkable_area(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `walkable_area_name` **)** *[PopochiuWalkableArea](./PopochiuWalkableArea)*

  Returns the [PopochiuWalkableArea](./PopochiuWalkableArea) inside the *"walkable_areas"* group which `script_name` matches `walkable_area_name`.

* **get_walkable_areas()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuWalkableAreas](./PopochiuWalkableArea) inside the *"walkable_areas"* group.

* **set_active_walkable_area(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `walkable_area_name` **)** *void*

  Makes the [PopochiuWalkableArea](./PopochiuWalkableArea) which `name` matches `walkable_area_name` the active walkable area.****

* **set_is_current(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `value` **)** *void*

  Enables this room to listen for unhandled inputs when this is Popochiu´s current room.

## Private

* **_clear_navigation_path()** *void*

  Clears the path being used by a character to move from one point to another, and makes the character to idle.

* **_move_along_path(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `distance` **)** *void*

  Makes a character moves along the path calculated inside a [PopochiuWalkableArea](./PopochiuWalkableArea) from the position where the character is and the position where a click in the room was registered.

* **_update_navigation_path(** [PopochiuCharacter](./PopochiuCharacter) `character`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `start_position`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `end_position` **)** *void*

  Determines the path to use when moving a character inside the room. If the character is ignoring walkable areas (`PopochiuCharacter.ignore_walkable_areas == true`), the path will be a line between the character´s position and the position where the click was registered, otherwise it will be the shortest path inside the active [PopochiuWalkableArea](./PopochiuWalkableArea) from the character´s position to the position inside the walkable area where the click was registered. 
