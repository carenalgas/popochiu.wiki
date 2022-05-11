# Description

This is the system main class, and is in charge of making the game to work. Is accessed (from any script) with **E** (E.g. `E.goto_room('Cave')`).

Some things you can do with it:

* Change to another room.
* Access the main camera.
* Access game settings.
* Run commands sequentialy.
* Utility methods.

Examples
```
E.current_room # The PopochiuRoom that is in screen.
E.run(['Player: Hi', '...']) # Makes the PC say "Hi" and the waits for one second.
E.shake_camera({strength = 8, duration = 12})
E.text_speed_idx # The current text speed
```

# Properties
<!--
| Type| Name (dflt) | Description |
| :--- | :--- | :--- |
| float | **skip_cutscene_time** (0.02) | The time it takes to skip a cutscene. |
-->
* Clickable **clicked** The last clicked node (of type Clickable (e.g. a PopochiuCharacter, a PopochiuProp, etc.)).
* PopochiuRoom **current_room** The room that is currently opened (on screen).


# Methods
<!--
| Type| Name | Description |
| :--- | :--- | :--- |
| void | run(instructions: Array, show_gi := true) | Excecutes a series of instructions one by one. Can show the GI once all instructions are ran. |
-->
* void **run(**`instructions: Array, show_gi := true`**)**

Excecutes a series of instructions one by one. By default shows the Graphic Interface once all instructions are ran.
```
E.run([
  'Player: Hi',
  '...',
  C.player.face_right(),
])
```

* void **goto_room(**`script_name := '', use_transition := true`**)**

Loads the room which `script_name` property is the one received as parameter. By default it uses an animation transition.

