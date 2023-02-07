![icon_character-x4](https://user-images.githubusercontent.com/4536477/168418958-d58826ca-5334-4734-82e6-a816720ae64f.png)

# Description

Inherits from [PopochiuClickable](./PopochiuClickable).

Any Object that can move, walk, navigate rooms, have an inventory, etc.



# Inspector

When you select a PopochiuCharacter in the scene tree of a PopochiuRoom, you'll see this message. That means you won't be able to modify the PopochiuCharacter properties while in the room' scene, except for its `position`. This is because that node instance will be deleted during runtime to be replaces by the one used globally by Popochiu.

You'll need to open the PopochiuCharacter' scene in order to modify its properties.

![character_inspector_in_room](https://user-images.githubusercontent.com/4536477/203992276-bdbf3bcb-a1bf-4328-be04-3b3caa186b53.png)



# Properties

## Enumerations

* **FlipsWhen**

  **NONE = 0** --- The `$Sprite` child doesn't flips when moving.

  **MOVING_RIGHT = 1** --- The `$Sprite` child flips (`flip_h = true`) when the character is moving to the right.

  **MOVING_LEFT = 2** --- The `$Sprite` child flips (`flip_h = true`) when the character is moving to the left.

* **Looking**

  **UP = 0** --- Indicates the character is looking up.

  **UP_RIGHT = 0** --- Indicates the character is looking up and right.

  **RIGHT = 0** --- Indicates the character is looking to the right.

  **RIGHT_DOWN = 0** --- Indicates the character is looking down and right.

  **DOWN = 0** --- Indicates the character is looking down.

  **DOWN_LEFT = 0** --- Indicates the character is looking down and left.

  **LEFT = 0** --- Indicates the character is looking to the left.

  **UP_LEFT = 0** --- Indicates the character is looking up and left.

## Signals

* **started_walk_to(** [PopochiuCharacter](./PopochiuCharacter) `character`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `start`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `end` **)**. Emitted when the character starts walking. As parameter it sends itself, the starting position and the ending position. [PopochiuRooms](./PopochiuRooms) connect to this signal in order to make a character move inside the room from `start` to `end`.
* **stoped_walk**. Emitted when the character stops walking.

## Export

* **can_move** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `true`. Whether the character can or not move.
* **flips_when** [FlipsWhen](./PopochiuCharacter#enumerations). *Default* `FlipsWhen.NONE`. When using the `$Sprite` child to render the character, it will flip horizontally when this node moves to the left if the property is equal to `FlipsWhen.LEFT`, it will flip when moving to the right if it is equal to `FlipsWhen.RIGHT`. Set the value of this property to `FlipsWhen.NONE` if you remove the `$Sprite` child in order to use another node to render the character.
* **follow_player** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the character should follor the player-controlled character when it moves through the room.
* **ignore_walkable_areas** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the character ignores or not walkable areas. If `true`, the character will move to any point where players click without taking into account walkable areas.
* **is_player** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the character is the one controller by the player.
* **text_color** [Color](https://docs.godotengine.org/en/stable/classes/class_color.html). *Default* `Color.white`. The color in which the dialogue lines of the character are rendered.
* **voices** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). *Default* `[]`. Array of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) where each element has `{ emotion = '', cue = '', variations = 0 }`. You can use it to define rules for playing audio cues when a character speaks with a specific emotion. Check [this video](https://youtu.be/VF7V6BJmQVQ?t=211) for an example.
* **walk_speed** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `200.0`. The speed at which the character will move. It is pixels per frame.

## Public

* **emotion** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. The current emotion used by the character.
* **is_moving** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the character is nor not moving.
* **last_room** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. Stores the `script_name` of the preiously visited [PopochiuRoom](./PopochiuRoom).

## Private

* **_looking_dir** [Looking](./PopochiuCharacter#enumerations). *Default* `Looking.DOWN`. Used to know the direction the character is looking to.



# Methods

## Virtual

> 🍑 For a detailed and exemplified description of all the virtual methods of this class (included those inherited from [PopochiuClickable](./PopochiuClickable)), go to the [Your scripts > Character](./Character#methods) page.

* **play_grab()** *void*

  Use it to play the grab animation of the character.

* **play_idle()** *void*

  Use it to play the idle animation of the character.

* **play_talk()** *void*

  Use it to play the talk animation of the character.

* **play_walk(** [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `target_pos` **)** *void*

  Use it to play the walk animation of the character.

## Public

* **face_clicked(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Makes the character face left or right depending on the direction of the clicked [PopochiuClickable](./PopochiuClickable) stored in [E.clicked](./Popochiu#properties). If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **face_left(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Sets `_looking_dir = Looking.LEFT` and yields until `idle()` is completed. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **face_right(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Sets `_looking_dir = Looking.RIGHT` and yields until `idle()` is completed. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **face_up(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Sets `_looking_dir = Looking.UP` and yields until `idle()` is completed. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **face_up_right(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Sets `_looking_dir = Looking.UP_RIGHT` and yields until `idle()` is completed. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **face_down(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Sets `_looking_dir = Looking.DOWN` and yields until `idle()` is completed. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **grab(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Calls `play_grab` and yields until the `character_grab_done` signal is emitted, then plays the idle animation. When running inside a cutscene ([E.run_cutscene()](./Popochiu#methods)), ignores the mentioned behavior if the cutscene is skipped. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **hide_helpers()** *void*

  Used by the plugin to hide the visual helpers that show the `baseline` and `walk_to_point` of the object in Godot´s 2D Canvas. It also hides the `$DialogPos` child.

* **idle(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Calls `playe_idle()` and then yields 0.2 seconds. When running inside a cutscene ( [E.run_cutscene()](./Popochiu#methods) ), ignores calling `play_idle()` if the cutscene is skipped. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **say(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `dialog`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Calls `play_talk()` and emits the `character_spoke` signal sending itself as parameter and the `dialog` line to show on screen. If an audio cue is defined for the emotion set in the dialogue line, then it is played by calling `A.play_no_block()`. When running inside a cutscene ( [E.run_cutscene()](./Popochiu#methods) ), it will ignore the previous mentioned instructions if the cutscene is skipped. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **show_helpers()** *void*

  Used by the plugin to make visible the visual helpers that show the `baseline` and `walk_to_point` of the object in Godot´s 2D Canvas. It also shows the `$DialogPos` child.

* **stop_walking(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Makes the character stop moving and emits the `stoped_walk` signal, then yields until the next frame. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **walk(** [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `target_pos`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_in_queue = true` **)** *void*

  Makes `is_moving = true` and sets the value of `_looking_dir` to `Looking.LEFT` or `Looking.RIGHT` depending on the movement direction calculated with `target_pos`. It calls `play_walk()`, and after emitting the `started_walk_to` signal, yields until the `character_move_ended` signal is triggered. When running inside a cutscene ( [E.run_cutscene()](./Popochiu#methods) ), ignores calling `play_walk()` if the cutscene is skipped, and also sets the `position` of the character to `target_pos`. If you want to use it outside [E.run()](./Popochiu#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **walk_to(** [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `pos` **)** *void*

  Makes the character walk to a coordinate. Meant to be used in [E.run()](./Popochiu#methods). Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **walk_to_hotspot(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `id` **)** *void*

  Makes the character walk to the [PopochiuHotspot](./PopochiuHotspot) (in the current room) which `script_name` is equal to `id`. Meant to be used in [E.run()](./Popochiu#methods). Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **walk_to_prop(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `id` **)** *void*

  Makes the character walk to the [PopochiuProp](./PopochiuProp) (in the current room) which `script_name` is equal to `id`. Meant to be used in [E.run()](./Popochiu#methods). Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **walk_to_room_point(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `id` **)** *void*

  Makes the character walk to a room point ([Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html)) (in the current room) which `name` is equal to `id`. Meant to be used in [E.run()](./Popochiu#methods). Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

## Set and get

* **get_dialog_pos()** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns the `y` position of the `$DialogPos` child. Used by the graphic interface to calculate where to show the dialogue lines of the character.

* **set_voices(** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) `value` **)** *void*

  Creates a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with `{ emotion = '', cue = '', variations = 0 }` each time a new element is added to the `voices` [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) in the Inspector. This dictionaries can be used to define the rules to play a set of audio cues depending on the emotion of each dialogue line. Check [this video](https://youtu.be/VF7V6BJmQVQ?t=211) for an example.


## Private

* **_get_vo_cue(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `emotion = ''` **)** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*

  Return the `script_name` of the audio cue to play when `say()` is called. This will take into account the number of variations defined to pick a random cue name based on that. Check [this video](https://youtu.be/VF7V6BJmQVQ?t=211) for an example.

* **_translate()** *void*

  Makes the `description` take the value returned by [E.get_text()](./Popochiu#methods) sending the `description_code` as parameter. This is used by the engine when translating the game in runtime.
