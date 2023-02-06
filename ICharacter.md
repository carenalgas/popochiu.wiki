> **IMPORTANT:** This are not all the properties and methods for this class. I'm showing the most important ones while I manage to work on something that makes the documentation process easier 🍑 . That, and maybe some things will change in the coming weeks 😊 .

# Description

Use it to make characters do actions. Is the shortcut for **ICharacter.gd**, and can be used (from any script) with **C** (E.g. `C.walk_to_clicked()`).

Some things you can do with it:

* Access the player character (PC) directly.
* Get any character.
* Make characters move or say something.

Examples
```
C.face_clicked() # Makes the PC look at the clicked node (of type Clickable)
C.character_say('Glottis', 'Hi Manny!') # Makes character Glottis greet
C.connect('character_spoke', self, '_do_something_after_spoke') # 
C.player.face_left() # Makes the PC look left
```

# Properties
* **player** _PopochiuCharacter_. The **PopochiuCharacter.gd** that is the current playable character.
* **characters** _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_. An array of **PopochiuCharacter.gd** with the instances of all the available characters in the game.
* **camera_owner** _PopochiuCharacter_. The **PopochiuCharacter.gd** the camera is following.

# Methods
* **change_camera_owner(** `c: PopochiuCharacter, is_in_queue: bool = true` **)** _void_

  Defines which **PopochiuCharacter** `c` will the camera follow. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **character_say(** `chr_name: String, dialog: String, is_in_queue: bool = true` **)** _void_

  Makes the **PopochiuCharacter** with `chr_name` (`script_name`) say a line of `dialog`. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

```GDScript
func on_room_transition_finished() -> void:
  # Glottis greets Manny and the code pauses until the player clicks anywhere
  yield(C.character_say('Glottis', 'Hi Manny', false), 'completed')

  # This will not pause the execution of consecutive lines
  C.character_say('Glottis', 'What are you doing here?', false)
```

* **character_walk_to(** `chr_name: String, position: Vector2, is_in_queue: bool = true` **)** _void_

  Makes the **PopochiuCharacter** with `chr_name` (`script_name`) move to `position` in the current room. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

```GDScript
# This is the CharacterGlottis.gd script file
func on_item_used(item: PopochiuInventoryItem) -> void:
  if item.script_name == 'Mice':
    # Make this character walk to the point with name Exit.
    yield(
      C.character_walk_to(self.script_name, room.get_point('Exit'), false),
      'completed'
    )
    C.character_say(self.script_name, 'What are you doing!!!???', false)
```

* **face_clicked(** `is_in_queue: bool = true` **)** _void_

  Makes the PC (player character) look at the last clicked **PopochiuClickable**. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **get_character(** `script_name: String` **)** _PopochiuCharacter_

  Looks for a **PopochiuCharacter** whith `script_name` and returns it, otherwise returns `null`.

  > It looks for the **PopochiuCharacter** in the array of `characters` in **Popochiu.gd**

* **get_character_ignore_walkable_areas(** `chr_name: String` **)** _bool_

  Gets the `ignore_walkable_areas` property value for the specified character. When this property is true, the character can move ignoring walkable areas boundaries. Useful in rooms with multiple walkable areas, when only certain actions may allow to walk from one to the other.

* **is_valid_character(** `script_name: String` **)** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_

  Checks if the character with `script_name` exists in the array of **PopochiuCharacter** instances in this class.

* **player_say(** `dialog: String, is_in_queue: bool = true` **)** _void_

  Makes the PC (player character) say `dialog`. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

```GDScript
func on_room_transition_finished() -> void:
  yield(C.player_say("I'm not in a run", false), 'completed')
  E.run([
    C.player_say("Now I'm in a run")
  ])
```

* **player_walk_to(** `position: Vector2, is_in_queue: bool = true` **)** _void_

  Makes the PC (player character) walk to a `position` in the current room. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

```GDScript
func on_room_transition_finished() -> void:
  yield(
    C.player_walk_to(room.get_hotspot('Stairs').walk_to_point, false),
    'completed'
  )

  E.run([
    'Player: What!?',
    'Player: I have to climb all those steps?'
  ])
```

* **set_character_ignore_walkable_areas(** `chr_name: String, value: bool` **)** _void_

  Sets the `ignore_walkable_areas` property for the specified character. When this property is true, the character can move ignoring walkable areas boundaries. Useful in rooms with multiple walkable areas, when only certain actions may allow to walk from one to the other.

* **walk_to_clicked(** `is_in_queue: bool = true` **)** _void_

  Makes the PC (player character) walk to the ***walk_to_point*** position of the last clicked **PopochiuClickable** (e.g. a PopochiuProp, a PopochiuHotspot, another PopochiuCharacter) in the current room.

![C walk_to_clicked](https://user-images.githubusercontent.com/4536477/169019794-514590ac-d312-4b63-afab-47b283d3a200.gif)

☝️  _The clicked prop (the file cabinet) and hotspots (the blueprint and the window) in this room have this:_
```GDScript
func on_interact() -> void:
  C.walk_to_clicked(false)
```

# Signals
* **character_move_ended(** character: PopochiuCharacter **)**

  Emitted when a `character` finishes moving through a room. This happens in the `_clear_navigation_path()` method of **PopochiuRoom.gd**.

* **character_spoke(** character: PopochiuCharacter, message: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) **)**

  Emitted when a `character` says `message`. This is what makes the graphic interface display the text of what the character is saying. Emitted by the `say()` method in **PopochiuCharacter.gd**.

<!--
* **character_grab_done(** character: PopochiuCharacter **)**

  `⌛ coming soon...`
-->
