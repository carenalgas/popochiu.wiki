# Installation

### Get Godot
Popochiu works on Godot 3.3 and later versions.
> This steps are for a Windows setup and a new Godot user. If you have experience with Godot, and with using addons, jump to [Popochiu dock (quick view)](./Getting-started#popochiu-dock-quick-view)
1. Download the latest version of the engine [here](https://godotengine.org/download).
2. Unzip its content and open the **.exe** file.
3. Create a new project by clicking the _**New project**_ button.
4. Give it a name and then click on _**Create Folder**_.
5. Click on _**Create & Edit**_. The Editor will open.

### Get Popochiu
[![Popochiu itch.io](./images/getting_started-itch_cover.png)
1. Download **Popochiu** from its [itch.io page](https://mapedorr.itch.io/popochiu). Or directly from [here](https://github.com/mapedorr/popochiu/archive/refs/heads/main.zip).
2. Unzip the file and copy the **addons** folder into your project's folder.
   > If you don't know where your project is, right-click the _**res://**_ folder in the **FileSystem** dock and then select _**Open in File Manager**_.
3. Enable the plugin: _**Project > Project Settings... > Plugins**_ (the tab on the top). Click on the _**Enable**_ checkbox.
4. A popup will ask you to restart Godot. Close the **Project Settings** window and then _**Project > Reload Current Project**_.
5. You'll see the Popochiu dock at the right. And this message in the **Output** panel.
```
[es] Estás usando Popochiu, un plugin para crear juegos point n' click
[en] You're using Popochiu, a plugin for making point n' click games
▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒ \( o )3(o)/ ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
```

# Popochiu Objects

- ![Room icon](./images/icon_room-trimmed.png) **Rooms**: Are the scenes of the game. Here is where characters can move. You can use them to build other scenes like: main menu, a splash screen, logo, and so on.
  - ![Prop icon](./images/icon_prop-trimmed.png) **Props**: The visual Objects in the room, including background and foreground. They can have interaction.
  - ![Hotspot icon](./images/icon_hotspot-trimmed.png) **Hotspots**: Clickable areas in the room.
  - ![Walkable area icon](./images/icon_walkable_area-trimmed.png) **Walkable areas**: The areas where characters can move.
  - ![Region icon](./images/icon_region-trimmed.png) **Regions**: Areas that can trigger events when the player walks on them.
  - ![Point icon](./images/icon_point-trimmed.png) **Points**: Named [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) that can be easily accessed in scripts (i.e. to make characters move to them).
- ![Character icon](./images/icon_character-trimmed.png) **Characters**: Antthing that can talk, walk, move between rooms, etc.
- ![Inventory item icon](./images/icon_inventory_item-trimmed.png) **Inventory items**: Items that can be collected and used on other objects (like props, hotspots, characters, other inventory items).
- ![Dialog icon](./images/icon_dialog-trimmed.png) **Dialogs**: Branching dialogs that show options for players to select and trigger actions.
- **AudioCues**: Audio clips (music or sounds) that can be played, faded, or stopped. You can modify their properties to alter how they sound. They are grouped in: music, sound effects, voices, and graphic interface (UI).

# Popochiu dock (quick view)

![First time](./images/getting_started-popochiu_dock.png)

## Main tab

![Main tab](./images/main_tab.png)

Shows the Rooms, Characters, Inventory items and Dialog trees in your game. You can think of it as the hub for your project. In each group you'll see a button to create ➕ a new object for each type.

You can read more about this [here](./Main-tab).

## Room tab

![Room tab](./images/room_tab.png)

Shows the Props, Hotspots, Walkable areas, Regions and Points (not working at the moment) in the Room that is being edited in the Editor. The Props, Hotspots, Walkable areas and Regions groups have a create ➕ button that will allow you to create a node of each type. The name of the room appears on the top with a blue background.

You can read more about this [here](./Room-tab).

## Audio tab

![Audio tab](./images/audio_tab.png)

Shows the audio files in the project. Popochiu defines four categories for this: music, sound effects (sfx), voices, and graphic interface (a.k.a. UI).

You can read more about this [here](./Audio-tab).

## Settings

![Settings](./images/settings.png)

Allows you to modify properties related to the game behavior.

You can edit this properties by clicking the **Settings** button in the footer of the Popochiu dock:

![Settings button](./images/getting_started-settings_button.png)

You can read more about this [here](./Settings).



# Popochiu core (quick view)

When scripting, Popochiu gives you access to functions that will help you to make an adventure game. Those functions are split between Engine ([E](./Popochiu)), Room ([R](./IRoom)), Character ([C](./ICharacter)), Inventory ([I](./IInventory)), Dialog ([D](./IDialog)), Audio ([A](./IAudio)), Graphic interface ([G](./IGraphicInterface)), and Cursor ([Cursor](./Cursor)). The letters are the names you have to use when writting code. Those are Singleton classes you can use in any script.

**Let's see examples of each one:**

* [E. (for Engine)](./Popochiu) Is the shortcut for `Popochiu.gd`. It is the system main class, and is in charge of a making the game you build to work.
  ```gdscript
  E.goto_room('FirstFloor')
  E.run([
    'Player(Happy): Hi',
    'Player: How is it going?'
  ])
  E.wait(3)
  E.current_room.get_props()
  E.runnable(self, 'open_vault', [], 'completed')
  ```

* [R. (for Room)](./IRoom) The shortcut for `IRoom.gd`. The singleton that you can use to access props, hotspots, regions and walkable areas in the current room; or to access to data from other rooms.
  ```gdscript
  R.get_prop('DeckOfcards')
  R.get_hotspot('Window')
  R.Garage.state.is_locked = false
  ```

* [C. (for Character)](./ICharacter) The shortcut for `ICharacter.gd`. The singleton that you can use to make characters do actions.
  ```gdscript
  C.walk_to_clicked()
  C.player_say('My scythe!')
  C.get_character('Meche').face_left()
  C.get_character('Glottis')
  C.character_say('Glottis', 'Ey! Manny')
  ```
  > ⬇️ Since version 1.9.0 ⬇️
  ```gdscript
  C.Meche.face_left()
  C.Glottis.say('Ey! Manny')
  C.Glottis.walk_to_prop('Car')
  ```

* [I. (for Inventory).](./IInventory) The shortcut for `IInventory.gd`. Use it to handle the inventory.
  ```gdscript
  I.add_item('Key')
  I.add_item_as_active('CeremonialBread')
  I.remove_item('Beer')
  I.set_active_item('ChewingGum')
  ```
  > ⬇️ Since version 1.9.0 ⬇️
  ```gdscript
  I.Key.add()
  I.CeremonialBread.add_as_active()
  I.Beer.remove()
  I.ChewingGum.set_active()
  ```

* [D. (for Dialog).](./IDialog) The shortcut for `IDialog.gd`. Use it to start branching dialog.
  ```gdscript
  D.show_dialog('Welcome')
  D.show_inline_dialog(['Yes', 'Nope', "Don't know..."])
  ```
  > ⬇️ Since version 1.9.0 ⬇️
  ```gdscript
  D.Welcome.start()
  ```

* [A. (for Audio).](./IAudio) The shortcut for `IAudio.gd`. Use it to play music and sounds.
  ```gdscript
  A.play('sfx_open_door')
  A.play_music('mx_shop')
  A.change_cue_pitch('sfx_alarm', 2.1)
  ```
  > ⬇️ Since version 1.9.0 ⬇️
  ```gdscript
  A.sfx_open_door.play()
  A.mx_shop.play_now()
  A.sfx_alarm.change_stream_pitch(2.1)
  ```

* [G. (for Graphic interface).](./IGraphicInterface) The shortcut for `IGraphicInterface.gd`. Use it to show or hide elements in the graphic interface.
  ```gdscript
  G.hide_interface()
  G.show_history()
  G.show_inventory()
  ```

* [Cursor. (for the mouse pointer).](./Cursor) The shortcut for `Cursor.tscn`. Use it to show or hide the mouse pointer.
  ```gdscript
  Cursor.set_cursor(Cursor.Type.WAIT)
  Cursor.toggle_visibility(false)
  Cursor.block()
  ```