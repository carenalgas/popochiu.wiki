# Description

This is the system main class, and is in charge of making the game to work. Is the shortcut for **Popochiu.gd**, and can be used (from any script) with **E** (E.g. `E.goto_room('Cave')`).

Some things you can do with it:

* Change to another room.
* Access the main camera and some game settings.
* Run commands sequentialy (even in a form that makes the skippable).
* Use some utility methods (such as making a function of yours able to be in a run queue).

Examples
```
E.current_room # The PopochiuRoom that is currently open.
E.run(['Player: Hi', '...']) # Makes the PC say "Hi" and then waits for one second.
E.shake_camera({strength = 8, duration = 12})
E.text_speed_idx # The current dialog text speed
```

# Properties
* **clicked** _PopochiuClickable_. The last clicked node of type PopochiuClickable (e.g. a PopochiuCharacter, a PopochiuProp, etc.).
* **current_room** _PopochiuRoom_. The room that is currently opened (on screen).
* **cutscene_skipped** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_. If `true`, the current cutscene was skipped (done with **popochiu-skip** (_Escape_ in the ***InputMap***)).
* **game_height** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_. The height (in pixels) of the game's viewport.
* **game_width** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_. The width (in pixels) of the game's viewport.
* **half_height** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_. The half height of the game's viewport.
* **half_width** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_. The half width of the game's viewport.
* **history** _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_. Array of _[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)_ that stores information about the actions done by players.
  ```
  # An example of how the history may look. Last actions go first.
  [
    {"character": "Manny", "text": "That's where I keep my suit and my scythe."},
    {"action": "Looked at: FileCabinet"},
    {"character": "Manny", "text": "Hi. My name is Calavera, Manny Calavera"}
  ]
  ```
* **in_run** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_. If `true`, Popochiu is busy excecuting queue commands.
* **rooms_states** _[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)_. Stores the state of all rooms. Each room is stored by its `script_name` as the unique key.
  ```
  # The PC started in Office, then moved to Garage, and then went back to Office.
  {
    "Office": {
      "visited": true,
      "visited_first_time": false,
      "visited_times": 2
    },
    "Garage": {
      "visited": true,
      "visited_first_time": true,
      "visited_times": 1
    },
  }
  ```

# Methods
* **goto_room(**`script_name: String, use_transition: bool = true`**)** _void_

Loads the room with `script_name`. `use_transition` can be used to trigger a fade out animation before loading the room, and a fade in animation once it is ready.

* **run(**`instructions: Array, show_gi: bool = true`**)** _void_

Excecutes a series of `instructions` one by one. `show_gi` determines if the Graphic Interface will appear once all instructions are ran. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).
```
yield(E.run([
  'Player: Hi',
  '...',
  C.player.face_right(),
]), 'completed')
prints('This will appear once all the instructions have run')
```
> When characters talk, it will continue to the next instruction after players click the screen anywhere (unless automatic text continue is enabled).
