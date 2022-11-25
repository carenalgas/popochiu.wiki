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

  **NONE = 0** --- The Sprite child doesn't flips.

  **MOVING_RIGHT = 1** --- The Sprite child flips (`flip_h = true`) when the character is walking to the right.

  **MOVING_LEFT = 2** --- The Sprite child flips (`flip_h = true`) when the character is walking to the left..

* **Looking**

  **UP = 0** --- _TODO_.

  **UP_RIGHT = 0** --- _TODO_.

  **RIGHT = 0** --- _TODO_.

  **RIGHT_DOWN = 0** --- _TODO_.

  **DOWN = 0** --- _TODO_.

  **DOWN_LEFT = 0** --- _TODO_.

  **LEFT = 0** --- _TODO_.

  **UP_LEFT = 0** --- _TODO_.

## Signals

* **started_walk_to(** `PopochiuCharacter character, Vector2 start, Vector2 end` **)**.
* **stoped_walk**.

## Export

* **text_color** *[Color](https://docs.godotengine.org/en/stable/classes/class_color.html)*. *Default* `Color.white`.
* **is_player** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `false`.
* **flips_when** *[FlipsWhen](./PopochiuCharacter#enumerations)*. *Default* `0`.
* **voices** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*. *Default* `[]`. Array of [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the form of `{ emotion = '', cue = '', variations = 0 }`.
* **follow_player** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `false`.
* **walk_speed** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*. *Default* `200.0`.
* **can_move** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `true`.
* **ignore_walkable_areas** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `false`.

## Public

* **last_room** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*. *Default* `''`.
* **anim_suffix** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*. *Default* `''`.
* **is_moving** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `false`.
* **emotion** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*. *Default* `''`.

## Private

* **_looking_dir** *[Looking](./PopochiuCharacter#enumerations)*. *Default* `Looking.DOWN`.



# Methods

## Virtual

* **play_idle()** *void*

  _TODO_.
* **play_walk(** `target_pos: Vector2` **)** *void*

  _TODO_.
* **play_talk()** *void*

  _TODO_.
* **play_grab()** *void*

  _TODO_.

## Public

* **idle(** `is_in_queue := true` **)** *void*

  _TODO_.

* **walk(** `target_pos: Vector2, is_in_queue := true` **)** *void*

  _TODO_.

* **stop_walking(** `is_in_queue := true` **)** *void*

  _TODO_.

* **face_up(** `is_in_queue := true` **)** *void*

  _TODO_.

* **face_up_right(** `is_in_queue := true` **)** *void*

  _TODO_.

* **face_down(** `is_in_queue := true` **)** *void*

  _TODO_.

* **face_left(** `is_in_queue := true` **)** *void*

  _TODO_.

* **face_right(** `is_in_queue := true` **)** *void*

  _TODO_.

* **face_clicked(** `is_in_queue := true` **)** *void*

  _TODO_.

* **say(** `dialog: String, is_in_queue := true` **)** *void*

  _TODO_.

* **grab(** `is_in_queue := true` **)** *void*

  _TODO_.

* **hide_helpers()** *void*

  _TODO_.

* **show_helpers()** *void*

  _TODO_.


## Set and get

* **get_dialog_pos()** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  _TODO_.

* **set_voices(** `value: Array` **)** *void*

  _TODO_.


## Private

* **_translate()** *void*

  _TODO_.

* **_get_vo_cue(** `emotion := ''` **)** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*

  _TODO_.
