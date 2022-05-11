# Description

This is the system main class, and is in charge of making the game to work. Is the shortcut for **Popochiu.gd**, and can be used (from any script) with **E** (E.g. `E.goto_room('Cave')`).

Some things you can do with it:

* Change to another room.
* Access the main camera.
* Access game settings.
* Run commands sequentialy.
* Use some utility methods.

Examples
```
E.current_room # The PopochiuRoom that is currently open.
E.run(['Player: Hi', '...']) # Makes the PC say "Hi" and then waits for one second.
E.shake_camera({strength = 8, duration = 12})
E.text_speed_idx # The current dialog text speed
```

# Properties
<!--
| Type| Name (dflt) | Description |
| :--- | :--- | :--- |
| float | **skip_cutscene_time** (0.02) | The time it takes to skip a cutscene. |
-->
* **clicked** _Clickable_. The last clicked node of type Clickable (e.g. a PopochiuCharacter, a PopochiuProp, etc.).
* **current_room** _PopochiuRoom_. The room that is currently opened (on screen).

# Methods
<!--
| Type| Name | Description |
| :--- | :--- | :--- |
| void | run(instructions: Array, show_gi := true) | Excecutes a series of instructions one by one. Can show the GI once all instructions are ran. |
-->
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
