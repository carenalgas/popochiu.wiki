# Description

Use it to play music and sounds. Is the shortcut for **IAudio.gd**, and can be used (from any script) with **A** (E.g. `A.play_music('mx_garage')` or `E.mx_garage.play()`).

It is based on an audio cue system. Each audio file you add to the project should be assigned to a category: music, sfx, voice or ui, for Popochiu to create the corresponding audio cue (AudioCue).

> At the moment of writing, audio cues support only one file (clip). In the following versions of the plugin each cue will be able to have more than one clip so developers can add variations to their sounds without needing to code that behavior.

Some things you can do with it:

* Play and stop sounds and music.
* Change the pitch and volume for an AudioCue.

Examples
```GDScript
# Plays "the forest" music, with a fade of 1.5 secs, starting from 1.2 seconds
A.play_music_no_block('mx_forest', 1.5, 1.2)

# Plays the sound effect for opening a door, pausing the array of instructions until the audio finishes playing.
E.run([
  A.play('sfx_door_open'),
  'Player: What is this place?'
])
```

Or (since version 1.9.0 (no worries, the previous implementation will still work 😉)):
```GDScript
# Plays "the forest" music, with a fade of 1.5 secs, starting from 1.2 seconds
A.mx_forest.play_now(1.5, 1.2)

# Plays the sound effect for opening a door, pausing the array of instructions until the audio finishes playing.
E.run([
  A.sfx_door_open.play(),
  'Player: What is this place?'
])
```



# Properties

## Public

* **twelfth_root_of_two** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `pow(2.0, (1.0 / 12.0))`. Used to convert a pitch value in semitones to a right value to use when changing the `pitch_scale` of an [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) or an [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html). Related to [pitch adjustments](https://en.wikipedia.org/wiki/Twelfth_root_of_two#Pitch_adjustment).

## Private

* **_mx_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the music category like a map: `{ 'cue_name': AudioCue }`.
* **_sfx_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the sound effects category like a map: `{ 'cue_name': AudioCue }`.
* **_vo_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the voices category like a map: `{ 'cue_name': AudioCue }`.
* **_ui_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the graphic interface category like a map: `{ 'cue_name': AudioCue }`.
* **_active** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) that are currently active like a map: `{ 'cue_name': AudioCue }`.
* **_all_in_one** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) available in the **AudioManager** like a map: `{ 'cue_name': AudioCue }`.
* **_fading_sounds** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) that are fading like a map: `{ 'cue_name': AudioCue }`. This is used when stopping sounds that are fading.



# Methods

* **change_cue_pitch(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `pitch = 0.0` **)** *void*

  Sets [pitch_scale](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale) in the audio stream to `pitch` in the [AudioCue](./AudioCue) identified with `cue_name`.

* **change_cue_volume(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `volume = 0.0`**)** *void*

  Sets [volume](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-volume-db) in the audio stream to `volume` in the [AudioCue](./AudioCue) identified with `cue_name`.

* **get_cue_playback_position(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`**)** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns the playback position of the [AudioCue](./AudioCue) identified by `cue_name`. If not found, returns `-1.0`.

* **play(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  > 🤓 Use this to play an [AudioCue](./AudioCue) inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🤓

  Plays the [AudioCue](./AudioCue) identified with `cue_name` when running inside an [E.run()](./Popochiu#methods). If `wait_to_end` is `true` the function will pause until the audio clip finishes. You can play the clip from a specific `position_2d` in the scene if the [AudioCue](./AudioCue) has its ***is_2d*** property as `true`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

  ```GDScript
  # The player character (PC) will say "What is this?" once the audio clip finishes playing.
  yield(E.run([
    C.walk_to_clicked(),
    'Player: Lets see what we can find here.',
    A.play('sfx_locker_open', true),
    'Player: What is this?'
  ]), 'completed')
  ```

* **play_no_block(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  Plays the [AudioCue](./AudioCue) identified with `cue_name` when running outside an [E.run()](./Popochiu#methods). If `wait_to_end` is `true` the function will pause until the audio clip finishes. You can play the clip from a specific `position_2d` in the scene if the [AudioCue](./AudioCue) has its ***is_2d*** property as `true`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

  ```GDScript
  A.play_no_block('sfx_key')
  ```

  This is what you'll have to do in order to get the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) used to play an [AudioCue](./AudioCue).

  ```GDScript
  # Get the AudioStreamPlayer that plays sfx_locker_open
  var asp: AudioStreamPlayer = A.play_no_block('sfx_locker_open')

  # Do something with it
  asp.pitch_scale = A.semitone_to_pitch(-5.0)
  ```

* **play_fade(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `duration = 1.0`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `from = -80.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `to = INF`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  > 🤓 Use this to play an [AudioCue](./AudioCue) inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🤓
  
  Same as `play()` but with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

  ```GDScript
  # Plays sfx_locker_open with a fade of 2 seconds.
  # Won't pause the queue of instructions waiting for the clip to end.
  yield(E.run([
    C.walk_to_clicked(),
    A.play_fade('sfx_turn_on_pc', 2.0),
    'Player: I should not being doing this.'
  ]), 'completed')
  ```

* **play_fade_no_block(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `duration = 1.0`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `from = -80.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `to = INF`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  Same as `play_no_block()` but with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.
  
  ```GDScript
  # Plays sfx_locker_open with a fade of 2 seconds.
  # Will pause the method waiting for the clip to end.
  yield(A.play_fade_no_block('sfx_turn_on_pc', 2.0, true), 'completed')

  # Once the sound effect stops playing, characters will say something
  E.run([
    "Player: I'm ready to use this computer now",
    "Popsy: Let's check the email"
  ])
  ```

* **play_music(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `music_position = 0.0`**)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  > 🤓 Use this to play an [AudioCue](./AudioCue) inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🤓
  
  Plays the music track named `cue_name`. It can fade for `fade_duration` seconds. You can change the track starting position in seconds with `music_position`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio track.

  ```GDScript
  func on_room_transition_finished() -> void:
    E.run([
      A.play_music('mx_classic', 1.5),
      A.play('sfx_intro),
      "Player: I like this music..."
    ])
  ```

* **play_music_no_block(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `music_position = 0.0`**)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  Plays the music track named `cue_name` when running outside an [E.run()](./Popochiu#methods). It can fade for `fade_duration` seconds. You can change the track starting position in seconds with `music_position`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio track.

  ```GDScript
  func on_interact() -> void:
    A.play_music_no_block('mx_radio_emotion')

    E.run([
      "Player: Wait... that radio station",
      '...',
      "Player: Is it Fernando Martínez?"
    ])
  ```

* **semitone_to_pitch(**`pitch: float`**)** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_

  Transforms `pitch` to a value that can be used to modify the ***pitch_scale*** of an [AudioStreamPlayer]((https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale)) or an [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html#class-audiostreamplayer2d-property-pitch-scale).

* **stop(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0` **)** *void*

  > 🍑 Use this to play an [AudioCue](./AudioCue) inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🍑
  
  Stops the [AudioCue](./AudioCue) with `cue_name`. Can use a fade that will last `fade_duration` seconds. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  **Use it to stop music too**.

  ```GDScript
  func on_interact() -> void:
    E.run([
      "Player: I'm tired of this shit!!!",
      A.stop('mx_classic'),
      '....',
      "Player: That's better"
    ])
  ```

* **stop_no_block(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0` **)** *void*

  Stops the [AudioCue](./AudioCue) with `cue_name`. Can use a fade that will last `fade_duration` seconds. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  **Use it to stop music too**.

  ```GDScript
  func on_room_exited() -> void:
    A.stop_no_block('mx_bar', 2.0)
    A.stop_no_block('sfx_bar_ambience', 2.0)
  ```