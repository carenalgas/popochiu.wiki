# Description

Use it to play music and sounds. Is the shortcut for **AudioManager.gd**, and can be used (from any script) with **A** (E.g. `A.play_music('mx_garage')`).

Some things you can do with it:

* Play and stop sounds and music.
* Change the pitch for and AudioCue.

Examples
```
A.play_music('mx_forest', false, 1.2) # Plays "the forest" music outside an E.run() starting from 1.2 seconds
# Plays the sound effect for opening a door, inside E.run(), and blocking its array of instructions until the audio finishes playing.
A.play({
  cue_name = 'sfx_door_open',
  is_in_queue = true, 
  wait_audio_complete = true,
})
```

# Properties
TODO

# Methods
TODO
