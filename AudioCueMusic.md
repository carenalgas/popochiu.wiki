# Description

Inherits [AudioCue](./AudioCue).

An [AudioCue](./AudioCue) intended to play music.



# Methods

## Public

* **play(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `music_position = 0.0` **)** *void*

  > 🍑 Use this to play this audio cue inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🍑
  
  Plays the music track. It can fade for `fade_duration` seconds. You can change the track starting position in seconds with `music_position`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  func on_room_transition_finished() -> void:
    E.run([
      A.mx_classic.play(1.5),
      A.sfx_intro.play(),
      "Player: I like this music..."
    ])
  ```

* **play_now(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `music_position = 0.0` **)** *void*

  Plays the music track immediately. It can fade for `fade_duration` seconds. You can change the track starting position in seconds with `music_position`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  func on_interact() -> void:
    A.mx_radio_emotion.play_now()

    E.run([
      '...',
      "Player: Wait...",
      "Player: That radio station",
      '...',
      "Player: Is it Fernando Martínez?"
    ])
  ```