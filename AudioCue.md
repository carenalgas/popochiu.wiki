# Description

Inherits [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html).

Defines the properties to use when the [AudioManager](https://github.com/mapedorr/popochiu/wiki/(A)-Audio) wants to play the [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html) linked to this object.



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

## Public

Nothing here yet.

## Private

Nothing here yet.



# Methods

## Virtual

Nothing here yet.

## Public

* **get_pitch()** [float](https://docs.godotengine.org/en/stable/classes/class_float.html)

  Returns the pitch to apply to the audio stream player that will play the audio linked to this audio cue. If `rnd_pitch` is different to `Vector2.ZERO`, a random pitch value (in semitones) will be generated and returned transformed to a valid pitch value. If `rnd_pitch` is equals to `Vector2.ZERO`, then the value returned will be `pitch` transformed from semitones to a valid pitch value.

## Set and get

Nothing here yet.

## Private

* **_get_rnd_pitch()** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns a random [float](https://docs.godotengine.org/en/stable/classes/class_float.html) between `rnd_pitch.x` and `rnd_pitch.y`.

* **_get_rnd_volume()** *[float](https://docs.godotengine.org/en/stable/classes/class_float.html)*

  Returns `volume` adding to it a random [float](https://docs.godotengine.org/en/stable/classes/class_float.html) between `rnd_volume.x` and `rnd_volume.y`.

* **_set_loop(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `value` **)** *void*

  Sets `value` to `loop`, and depending on the type of the audio file ([AudioStreamOGGVorbis](https://docs.godotengine.org/en/stable/classes/class_audiostreamoggvorbis.html), [AudioStreamMP3](https://docs.godotengine.org/en/stable/classes/class_audiostreammp3.html), or [AudioStreamSample](https://docs.godotengine.org/en/stable/classes/class_audiostreamsample.html) (for WAV files)), changes the corresponding property in the [AudioStream](https://docs.godotengine.org/en/stable/classes/class_audiostream.html).
