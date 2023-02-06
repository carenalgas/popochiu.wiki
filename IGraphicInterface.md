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
<!--
# Properties
TODO
-->

# Methods
* **block()** _void_

  Makes the Graphic Interface to block. This means that players won't be able to interact with anything until the Graphic Interface is freed. This will make the mouse pointer take the hourglass appearance.

* **display(** `msg: String, is_in_queue: bool = true` **)** _void_

  Shows `msg` in the center of the screen. If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).
  > Can be used as the narrator or to give instructions to players. The visual style of the node that shows this text can be modified in **DisplayBox.tscn**.
```GDScript
func on_interact() -> void:
  yield(G.display('Hi. I am the game.', false), 'completed')
```
![G display](https://user-images.githubusercontent.com/4536477/169503879-c86ded54-37a7-4c84-b56a-056843a9a213.gif)

* **done()** _void_

  Makes the Graphic Interface to unlock.

* **hide_interface()** _void_

  Makes the Graphic Interface to hide.

* **show_history()** _void_

  Makes the History popup to appear.

* **show_info(** `msg: String = ''` **)** _void_

  Shows `msg` at the bottom-center of the screen. This is what Popochiu uses to show the name of **PopochiuClickable**s when the mouse moves over them.

![G show_info](https://user-images.githubusercontent.com/4536477/169509571-40e5f0bd-0b51-478b-80e8-51fe22195dc9.gif)

* **show_interface()** _void_

  Makes the Graphic Interface to show.

# Signals

* **blocked**

  Emitted when ***block()*** is called. **GraphicInterface.gd** connects to this signal in order to block itself.

* **continue_clicked**

  [E](./Popochiu) connects to this signal to make commands in queue to progress. E.g. You could emit this signal in order to make instructions in a run to continue without the players' intervention.

* **freed**

  Emitted when ***done()*** is called. **GraphicInterface.gd** connects to this signal in order to unlock itself.

* **history_opened**

  Emitted when ***show_history()*** is called.

* **interface_hidden**

  Emitted when ***hide_interface()*** is called.

* **interface_shown**

  Emitted when ***show_interface()*** is called.

* **show_box_requested(** message: String **)**

  Emitted when ***display()*** is called. **GraphicInterface.gd** connects to this signal in order to display `message` at the center of the screen.

* **show_info_requested(** info: String **)**

  Emitted when ***show_info()*** is called. **GraphicInterface.gd** connects to this signal in order to show `info` at the bottom-center of the screen.
