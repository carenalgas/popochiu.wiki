# Description

Inherits [Node](https://docs.godotengine.org/en/stable/classes/class_node.html).

This is the node in charge of playing sounds and music using [AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html) and [AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html).

It is loaded as a child of **Popochiu.tscn** at run time.



# Properties

## Constants

* **AudioCue** [AudioCue](./AudioCue). *Default* `preload('AudioCue.gd')`. Used to cast properties as [AudioCue](./AudioCue).

## Private

* **_mx_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the music category like a map: `{ 'cue_name': AudioCue }`.
* **_sfx_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the sound effects category like a map: `{ 'cue_name': AudioCue }`.
* **_vo_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the voices category like a map: `{ 'cue_name': AudioCue }`.
* **_ui_cues** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) in the graphic interface category like a map: `{ 'cue_name': AudioCue }`.
* **_active** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) that are currently active like a map: `{ 'cue_name': AudioCue }`.
* **_all_in_one** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) available in the **AudioManager** like a map: `{ 'cue_name': AudioCue }`.
* **_fading_sounds** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Stores all the [AudioCues](./AudioCue) that are fading like a map: `{ 'cue_name': AudioCue }`. This is used when stopping sounds that are fading.



# Methods

## Public

* **method_name(** [param_type](url) `param_name` **)** *return_type*

  _TODO_.

## Set and get

* **method_name(** [param_type](url) `param_name` **)** *return_type*

  _TODO_.

## Private

* **_method_name(** [param_type](url) `param_name` **)** *return_type*

  _TODO_.