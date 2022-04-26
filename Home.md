![cover](https://github.com/mapedorr/popochiu/blob/main/imgs/popochiu_hero.png "Popochiu")

**Popochiu is a Godot addon for creating 2D point n' click and graphic adventure games.**

It is inspired in [Adventure Game Studio](https://www.adventuregamestudio.co.uk/) and Unity's tool [PowerQuest](https://powerhoof.itch.io/powerquest).

# Features
* A great tool for creating 2D point n' click and graphic adventure games.
* Designed to offer the fast and easy-to-use workflow of Adventure Game Studio and PowerQuest.
* Camera follows the player character (PC).
* Main tab in Popochiu's dock is the hub for rooms, characters, inventory items and dialog trees.
* Room tab allows to create and delete props, hotspots and regions for the current room in the Editor.
* The Audio tab works as an interface to sort audio files by type: music, sound effects, voice and graphic interface. They can be added to each category automatically if the files have the corresponding prefix: mx_, sfx_, vo_, and ui_.
* Audio cues allow to set pitch and volume (both with randomization), and the result can be listen in the Audio tab with just a click.

### Scripting features
Popochiu has a function for queuing instructions: `E.run(instructions: Array)`. This is very useful to write not-branching conversations or reactions to player's actions in a simple way.
```gdscript
E.run([
    C.walk_to_clicked(), # Make the PC walk to the clicked node
    'Player: What is this?', # PC says something
    '...', # Wait 1 second
    'Player: Looks like someone likes whisky', # PC says something else
])
```

Here's an example of a not-branching dialog.
```gdscript
E.run([
    'Player: Hi',
    'Alien: I say hello to you, human', # The character named Alien says something
    "Player: I'm not human. I'm bug.",
    'Alien: No matter. Take this.',
    I.add_item('LaserPistol'), # Add the LaserPistol item to the inventory
    A.play({cue_name = 'sfx_new_item', is_in_queue = true}), # Play the audio for a new item
    'Player: Thanks...', # Be polite
])
```

# A quick example
[![A quick example of using Popochiu](http://img.youtube.com/vi/kS9mrP0tgUw/0.jpg)](http://www.youtube.com/watch?v=kS9mrP0tgUw)

In this YouTube video (with English subs) you can see how to quickly make a room with a character moving through it using Popochiu.

# Made with Popochiu
* [Pato & Lobo](https://perroviejo.itch.io/patolobo) | source code 👉 [here](https://github.com/Perro-Viejo/pato-and-lobo) 👈 
* [Tales of unsolved mysteries (in-development)](https://agar3s.itch.io/unsolvedmysteries) | source code 👉 [here](https://github.com/TalesOfUnsolvedMysteries/game_client) 👈

