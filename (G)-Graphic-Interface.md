# Description

Data and functions to work with the graphic interface (a.k.a. UI (but saying User is boring. We're making games, not apps)). Is the shortcut for **IGraphicInterface.gd**, and can be used (from any script) with **G** (E.g. `G.display("I'm the narrator?")`).

Some things you can do with it:

* Show messages in the middle of the sceen (like a narrator or a game message).
* Show info about things in the game (this will appear in the screen bottom centered).
* Show, hide and block the graphic interface.
* Show the history of in-game actions (interactions and conversations).

Examples
```
G.show_info('Click this to open the main menu')
G.display('There are no actions set for this object')
G.hide_interface()
G.connect('inventory_shown', self, '_play_inventory_sfx')
```

# Properties
TODO

# Methods
TODO

# Signals
TODO