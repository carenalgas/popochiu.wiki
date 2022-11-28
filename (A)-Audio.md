# Description

Use it to play music and sounds. Is the shortcut for **AudioManager.gd**, and can be used (from any script) with **A** (E.g. `A.play_music('mx_garage')`).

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
E.run([A.play('sfx_door_open'), 'Player: What is this place'])
```

# Properties

## Public

* **twelfth_root_of_two** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `pow(2.0, (1.0 / 12.0))`.

## Private

* **_mx_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.
* **_sfx_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.
* **_vo_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.
* **_ui_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.
* **_active** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.
* **_all_in_one** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.
* **_fading_sounds** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`.


# Methods

* **change_cue_pitch(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `pitch = 0.0` **)** *void*

  Sets [pitch_scale](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale) in the audio stream to `pitch` in the [AudioCue](./AudioCue) identified with `cue_name`.

* **change_cue_volume(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `volume = 0.0`**)** *void*

  Sets [volume](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-volume-db) in the audio stream to `volume` in the [AudioCue](./AudioCue) identified with `cue_name`.

* **get_cue_playback_position(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name`**)** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns the playback position of the [AudioCue](./AudioCue) identified by `cue_name`. If not found, returns `-1.0`.

* **play(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node)*

  Plays the [AudioCue](./AudioCue) identified with `cue_name` when running inside an [E.run()](./(E)-Engine#methods). If `wait_to_end` is `true` the function will pause until the audio clip finishes. You can play the clip from a specific `position_2d` in the scene if the [AudioCue](./AudioCue) has its ***is_2d*** property as `true`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  # The player character (PC) will say "What is this?" once the audio clip finishes playing.
  yield(E.run([
    C.walk_to_clicked(),
    'Player: Lets see what we can find here.',
    A.play('sfx_locker_open', true),
    'Player: What is this?'
  ]), 'completed')
  ```

  > It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

* **play_no_block(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node)*

  Plays the [AudioCue](./AudioCue) identified with `cue_name` when running outside an [E.run()](./(E)-Engine#methods). If `wait_to_end` is `true` the function will pause until the audio clip finishes. You can play the clip from a specific `position_2d` in the scene if the [AudioCue](./AudioCue) has its ***is_2d*** property as `true`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  A.play_no_block('sfx_key')
  ```

  > It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

  This is what you'll have to do in order to get the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) used to play an [AudioCue](./AudioCue).

  ```GDScript
  # Get the AudioStreamPlayer that plays sfx_locker_open
  var asp: AudioStreamPlayer = A.play_no_block('sfx_locker_open')

  # Do something with it
  asp.pitch_scale = A.semitone_to_pitch(-5.0)
  ```

* **play_fade(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `duration = 1.0`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `from = -80.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `to = INF`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node)*

  Same as `play()` but with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  # Plays sfx_locker_open with a fade of 2 seconds.
  # Won't pause the queue of instructions waiting for the clip to end.
  yield(E.run([
    C.walk_to_clicked(),
    A.play_fade('sfx_turn_on_pc', 2.0),
    'Player: I should not being doing this.'
  ]), 'completed')
  ```

  > It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

* **play_fade_no_block(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `cue_name = ''`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `duration = 1.0`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `from = -80.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `to = INF`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[Node](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node)*

  Same as `play_no_block()` but with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  # Plays sfx_locker_open with a fade of 2 seconds.
  # Won't pause the queue of instructions waiting for the clip to end.
  yield(A.play_fade_no_block('sfx_turn_on_pc', 2.0, true), 'completed')

  E.run([
    "Player: I'm ready to use this computer now",
    "Popsy: Let's check the email"
  ])
  ```

  > It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio cue.

* **play_music(**`cue_name: String, fade_duration: float = 0.0, music_position: float = 0.0, is_in_queue: bool = true`**)** _Node_

  Plays the music track named `cue_name`. It can fade for `fade_duration` seconds. You can change the track starting position in seconds with `music_position`. If you want to use it outside [E.run()](./(E)-Engine#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the [AudioCue](./AudioCue)'s ***is_2d*** property is `true`) that plays the audio track.

  ```GDScript
  func on_room_entered() -> void:
    A.play_music('mx_classic', 1.5, 0.0, false)
  ```

* **semitone_to_pitch(**`pitch: float`**)** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_

  Transforms `pitch` to a value that can be used to modify the ***pitch_scale*** of an [AudioStreamPlayer]((https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale)) or an [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html#class-audiostreamplayer2d-property-pitch-scale).

* **stop(**`cue_name: String, fade_duration: float = 0.0, is_in_queue: bool = true`**)** *void*

  Stops the [AudioCue](./AudioCue) with `cue_name`. Can use a fade that will last `fade_duration` seconds. If you want to use it outside [E.run()](./(E)-Engine#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  > Use it to stop music too.

  ```GDScript
  yield(C.walk_to_clicked(false), 'completed')
  A.stop('mx_classic', 2.0, false)
  E.run(['Player: Outside is so cold...'])
  ```