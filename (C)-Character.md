# Description

Use it to make characters do actions. Is the shortcut for **ICharacter.gd**, and can be used (from any script) with **C** (E.g. `C.walk_to_clicked()`).

Some things you can do with it:

* Access the player character (PC) directly.
* Get any character.
* Make characters move or say something.

Examples
```
C.face_clicked() # Makes the PC look at the clicked node (of type Clickable)
C.character_say('Glottis', 'Hi Manny!') # Makes character Glottis greet
C.connect('character_spoke', self, '_do_something_after_spoke') # 
C.player.face_left() # Makes the PC look left
```

# Properties
TODO

# Methods
TODO

# Signals
TODO