# Description

Use it to play music and sounds. Is the shortcut for **AudioManager.gd**, and can be used (from any script) with **A** (E.g. `A.play_music('mx_garage')`).

Some things you can do with it:

* Play and stop sounds and music.
* Change the pitch and volume for and AudioCue.

Examples
```GDScript
# Plays "the forest" music, with a fade of 1.5 secs, starting from 1.2 seconds, outside an E.run()
A.play_music('mx_forest', 1.5, 1.2, false)
# Plays the sound effect for opening a door, pausing the array of instructions until the audio finishes playing.
E.run([A.play('sfx_door_open', true), 'Player: What is this place'])
```

# Methods
* **change_cue_pitch(**`cue_name: String, new_pitch: float = 0.0, is_in_queue: bool = true`**)** _void_

  ...

* **change_cue_volume(**`cue_name: String, volume: float = 0.0`**)** _void_

  ...

* **get_cue_position(**`cue_name: String`**)** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_

  ...

* **play(**`cue_name: String = '', wait_audio_complete: bool = false, is_in_queue: bool = true, pos: Vector2 = Vector2.ZERO`**)** _Node_

  ...

* **play_fade(**`cue_name: String = '', wait_audio_complete: bool = false, duration: float = 1.0, from: float = -80.0, to: float = 0.0, is_in_queue: bool = true, pos: Vector2 = Vector2.ZERO`**)** _Node_

  ...

* **play_music(**`cue_name: String, fade_duration: float = 0.0, music_position: float = 0.0, is_in_queue: bool = true`**)** _void_

  ...

* **semitone_to_pitch(**`pitch: float`**)** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_

  ...

* **stop(**`cue_name: String, fade_duration: float = 0.0, is_in_queue: bool = true`**)** _void_

  ...