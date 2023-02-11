# Description

Inherits [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html).

Audio clips (music or sounds) that can be played, faded, or stopped. Defines the properties to use when the AudioManager wants to play the [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) linked to this object.



# Properties

## Export

* **attenuation** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `1.0`. Defines the attenuation to apply to the audio stream player to use when playing this cue. ⚠️ Not used in any script yet.
* **audio**  [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html). The resource of the audio file to play.
* **bus** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `'Master'`. The bus where the audio will be played.
* **is_2d** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the audio will be played as an [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) or an [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html).
* **loop** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the cue will loop when played.
* **max_distance** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `2000.0`. Defines the value to assign to the [max_distance](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html#class-audiostreamplayer2d-property-max-distance) property in the [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html) when the cue is 2D (`is_2d == true`).
* **pitch** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `0.0`. The pitch (in semitones) to apply to the `pitch_scale` property of the audio stream that will play this audio cue.
* **rnd_pitch** [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html). *Default* `Vector2.ZERO`. The lower (`Vector2.x`) and highest (`Vector2.y`) values to use when randomly altering the pitch of the audio to play.
* **rnd_volume** [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html). *Default* `Vector2.ZERO`. The lower (`Vector2.x`) and highest (`Vector2.y`) values to use when randomly altering the volume of the audio to play.
* **volume** [float](https://docs.godotengine.org/en/stable/classes/class_float.html). *Default* `1.0`. The volume for the audio to play.



# Methods

## Public

* **change_stream_pitch(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `pitch = 0.0` **)** *void*

  Changes to `pitch` the [pitch_scale](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-pitch-scale) in the audio stream that is playing the audio file of this [AudioCue](./AudioCue).

* **change_stream_volume(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `volume = 0.0` **)** *void*

  Changes to `volume` the [volume_db](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html#class-audiostreamplayer-property-volume-db) in the audio stream that is playing the audio file of this [AudioCue](./AudioCue).

* **fade(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `duration = 1.0`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `from = -80.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `to = INF`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*
  > 🍑 Use this to play an [AudioCue](./AudioCue) inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🍑.

  Plays this audie cue with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  # Plays sfx_turn_on_pc with a fade of 2 seconds.
  # Won't pause the queue of instructions waiting for the clip to end.
  yield(E.run([
    C.walk_to_clicked(),
    A.sfx_turn_on_pc.fade(2.0),
    'Player: I should not being doing this.'
  ]), 'completed')
  ```

* **fade_now(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `duration = 1.0`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `wait_to_end = false`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `from = -80.0`, [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `to = INF`, [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `position_2d = Vector2.ZERO` **)** *[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) / [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)*

  Plays immediately this audio cue with a fade that will last `duration` seconds. You can specify the starting volume with `from` and the target volume with `to`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield) if `wain_to_end` is `true`.

  ```GDScript
  # Plays sfx_turn_on_pc with a fade of 2 seconds.
  # Will wait for the fade to end.
  yield(A.sfx_turn_on_pc.fade_now(2.0, true), 'completed')

  # Once the sound effect stops playing, characters will say something
  E.run([
    "Player: I'm ready to use this computer now",
    "Popsy: Let's check the email"
  ])
  ```

* **get_pitch()** [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

  Returns the `pitch_scale` to apply to the audio stream player that will play the audio of this audio cue. If `rnd_pitch` is different to `Vector2.ZERO`, a random pitch value (in semitones) will be generated and returned transformed to a valid pitch value. If `rnd_pitch` is equals to `Vector2.ZERO`, then the value returned will be `pitch` transformed from semitones to a valid pitch value.

* **stop(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0` **)** *void*

  > 🍑 Use this to stop the audio cue inside an [E.run()](./Popochiu#methods) (a.k.a. queue of instructions) 🍑
  
  Stops the audio cue. Can use a fade that will last `fade_duration` seconds. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  func on_interact() -> void:
    E.run([
      "Player: I'm tired of this shit!!!",
      A.mx_classic.stop(),
      A.sfx_radio_noise.stop(),
      '....',
      "Player: That's better"
    ])
  ```

* **stop_now(** [float](https://docs.godotengine.org/en/stable/classes/class_float.html) `fade_duration = 0.0` **)** *void*

  Stops the audio cue. Can use a fade that will last `fade_duration` seconds. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

  ```GDScript
  func on_room_exited() -> void:
    A.mx_bar.stop_now(2.0)
    A.sfx_bar_ambience.stop_now(2.0)
  ```

## Set and get

* **set_values(** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) `values` **)** *void*

  Maps the values in `values` to the properties of this audio cue.
  
  > Used by **TabAudio.gd** when changing the script of the audio cue to one of the types: [AudioCueSound](./AudioCueSound) or [AudioCueMusic](./AudioCueMusic).

* **get_values()** *[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)*

  Returns the properties of this audio cue as a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html).

  > Used by **TabAudio.gd** when changing the script of the audio cue to one of the types: [AudioCueSound](./AudioCueSound) or [AudioCueMusic](./AudioCueMusic).

## Private

* **_get_rnd_pitch()** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns a random [float](https://docs.godotengine.org/en/stable/classes/class_float.html) between `rnd_pitch.x` and `rnd_pitch.y`.

* **_get_rnd_volume()** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns `volume` adding to it a random [float](https://docs.godotengine.org/en/stable/classes/class_float.html) between `rnd_volume.x` and `rnd_volume.y`.

* **_set_loop(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `value` **)** *void*

  Sets `value` to `loop`, and depending on the type of the audio file ([AudioStreamOGGVorbis](https://docs.godotengine.org/en/stable/classes/class_audiostreamoggvorbis.html), [AudioStreamMP3](https://docs.godotengine.org/en/stable/classes/class_audiostreammp3.html), or [AudioStreamSample](https://docs.godotengine.org/en/stable/classes/class_audiostreamsample.html) (for WAV files)), changes the corresponding property in the [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html).
