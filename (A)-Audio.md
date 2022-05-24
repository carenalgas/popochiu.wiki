# Description

Use it to play music and sounds. Is the shortcut for **AudioManager.gd**, and can be used (from any script) with **A** (E.g. `A.play_music('mx_garage')`).

It is based on an audio cue system. Each audio file you add to the project should be assigned to a category: music, sfx, voice or ui, for Popochiu to create the corresponding audio cue (AudioCue).

> At the moment of writing, audio cues support only one file (clip). In the following versions of the plugin each cue will be able to have more than one clip so developers can add variations to their sounds without needing to code that behavior.

Some things you can do with it:

* Play and stop sounds and music.
* Change the pitch and volume for an AudioCue.

Examples
```GDScript
# Plays "the forest" music, with a fade of 1.5 secs, starting from 1.2 seconds, outside E.run()
A.play_music('mx_forest', 1.5, 1.2, false)
# Plays the sound effect for opening a door, pausing the array of instructions until the audio finishes playing.
E.run([A.play('sfx_door_open', true), 'Player: What is this place'])
```

# Methods
* **change_cue_pitch(**`cue_name: String, pitch: float = 0.0`**)** _void_

  Changes the [pitch_scale](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale) to `pitch` of the AudioCue named `cue_name`.

* **change_cue_volume(**`cue_name: String, volume: float = 0.0`**)** _void_

  Changes the [volume](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-volume-db) to `volume` of the AudioCue named `cue_name`.

* **get_cue_playback_position(**`cue_name: String`**)** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_

  Returns the playback position of the AudioCue named `cue_name`. If not found, returns `-1.0`.

* **play(**`cue_name: String = '', wait_to_end: bool = false, is_in_queue: bool = true, position_2d: Vector2 = Vector2.ZERO`**)** _Node_

  Plays the AudioCue named `cue_name`. If `wait_to_end` is `true` the function will pause until the audio clip finishes. If you want to use it outside [E.run()](./(E)-Engine#methods), send `is_in_queue` as `false`. You can play the clip from a specific `position_2d` in the scene if the AudioCue has its ***is_2d*** property as `true`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the AudioCue's ***is_2d*** property is `true`) that plays the audio cue.

  ```GDScript
  # The player character (PC) will say "What is this?" once the audio clip finishes playing.
  yield(E.run([
    C.walk_to_clicked(),
    'Player: Lets see what we can find here.',
    A.play('sfx_locker_open', true),
    'Player: What is this?'
  ]), 'completed')
  ```

  This is what you'll have to do in order to get the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) used to play an AudioCue.

  ```GDScript
  # Get the AudioStreamPlayer that plays sfx_locker_open
  var asp: AudioStreamPlayer = yield(
    A.play('sfx_locker_open', false, false),
    'completed'
  )

  # Do something with it
  asp.pitch_scale = A.semitone_to_pitch(-5.0)
  ```

* **play_fade(**`cue_name: String = '', wait_to_end: bool = false, duration: float = 1.0, from: float = -80.0, to: float = 0.0, is_in_queue: bool = true, position_2d: Vector2 = Vector2.ZERO`**)** _Node_

  Same as `play` but with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the AudioCue's ***is_2d*** property is `true`) that plays the audio cue.

  ```GDScript
  # Plays sfx_locker_open with a fade of 2 seconds.
  # Won't pause the queue of instructions waiting for the clip to end.
  yield(E.run([
    C.walk_to_clicked(),
    A.play_fade('sfx_locker_open', false, 2.0),
    'Player: I should not being doing this.'
  ]), 'completed')
  ```

* **play_music(**`cue_name: String, fade_duration: float = 0.0, music_position: float = 0.0, is_in_queue: bool = true`**)** _Node_

  Plays the music track named `cue_name`. It can fade for `fade_duration` seconds. You can change the track starting position in seconds with `music_position`. If you want to use it outside [E.run()](./(E)-Engine#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  It returns the [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) (or [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) if the AudioCue's ***is_2d*** property is `true`) that plays the audio track.

  ```GDScript
  func on_room_entered() -> void:
    A.play_music('mx_classic', 1.5, 0.0, false)
  ```

* **semitone_to_pitch(**`pitch: float`**)** _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_

  Transforms `pitch` to a value that can be used to modify the ***pitch_scale*** of an [AudioStreamPlayer]((https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale)) or an [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html#class-audiostreamplayer2d-property-pitch-scale).

* **stop(**`cue_name: String, fade_duration: float = 0.0, is_in_queue: bool = true`**)** _void_

  Stops the AudioCue with `cue_name`. Can use a fade that will last `fade_duration` seconds. If you want to use it outside [E.run()](./(E)-Engine#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  > Use it to stop music too.

  ```GDScript
  yield(C.walk_to_clicked(false), 'completed')
  A.stop('mx_classic', 2.0, false)
  E.run(['Player: Outside is so cold...'])
  ```