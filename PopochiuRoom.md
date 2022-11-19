![icon_room-x4](https://user-images.githubusercontent.com/4536477/168418693-438b1c42-d480-442d-8569-9adf0d3380a5.png)

# Description

Rooms are the main scenes of each project.

# Properties

* **script_name** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). The identifier of the room.
* **has_player** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). Indicated to Popochiu if this room should add the Playable Character to its Characters node.
* **hide_gi** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). Use it to hide the graphic interface when in this room. Useful for cutscenes, splash screens and menus.
* **limit_left** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). Defines the left limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_right** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). Defines the right limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_top** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). Defines the top (up) limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.
* **limit_bottom** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). Defines the bottom (down) limit of the camera relative to the size of the game window. Use this on rooms that are bigger than the game window to make Popochiu know where the camera should start moving.

# Methods

## Virtual

## Public

## Private