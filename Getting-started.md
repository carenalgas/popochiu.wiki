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
[![Popochio itch.io](https://img.itch.zone/aW1nLzgwMjk3MjUucG5n/315x250%23c/tss%2Fl1.png)](https://mapedorr.itch.io/popochiu)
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

# Popochiu dock (quick view)

![Popochiu dock empty](https://user-images.githubusercontent.com/4536477/165502070-0a90a65b-20bd-4224-a918-24751e59c7ab.png)

## Main tab
Shows the Rooms, Characters, Inventory items and Dialog trees in your game. You can think of it as the hub for your project. In each group you'll see a button to create ➕ the corresponding scene for each type (in the screenshot above, to see those buttons one have to click the group header).

![Popochiu Main tab](https://user-images.githubusercontent.com/4536477/165510846-987e071b-904b-4be6-bb59-105c3eeac8c4.png)

Things to highlight in the screenshot:
* To go to the folder (in the **FileSystem** dock) where the files for each object are placed, click the corresponding row. In the screenshot, the **Beetle** character shows this.
* Click the 🎬 icon to open the object's scene file (**.tscn**) in the Editor.
* Use the three-vertical-dots-button to open the actions menu for each type. Some actions will appear for specific objects, but others are common to everyone:
  * 🗑️ Remove the object from Popochiu's core (this will make it unavailable). This option allows you to delete all the files in the system too!
  * If an object is found but is not available in Popochiu's core, the _**Add to Popochiu**_ will be enabled to allow you to add it to it.
  * The ❤️ option defines the room that will load first when running the project (_**F5**_). In the screenshot, the **Lobby** is the main scene. This option will appear only for rooms.
  * That 🔑 in the **Usb** inventory item indicates that it will be added to the inventory when the game starts. You can toggle this using the option that will appear only for this objects.

## Room tab

Shows the Props, Hotspots, Regions and Points (not working at the moment) in the Room that is being edited in the Editor. The props, hotspots and regions groups have a create ➕ button that will allow you to create a node of each type. The name of the room appears on the top with a blue background.

![Popochiu Room tab](https://user-images.githubusercontent.com/4536477/165951991-02780465-2f0f-417d-9aa3-bec73f3097fa.png)

Things to highlight in the screenshot:
* If you click a row in any group the corresponding node in the scene tree will be selected. Therefore the view in the Editor will change to 2D to show you the node. In the screenshot below that is shown in the Whisky prop.
* If you double-click a row in any group it will open the script for that node.
* The three-vertical-dots-button opens a context menu for each type. At the moment you can only 🗑️ Remove the node from the scene (this option allows you to delete all the files in the system too!).

## Audio tab

Shows the audio files in the project. Popochiu defines four categories for this: music, sound effects (sfx), voices, and graphic interface (a.k.a. UI). And it has an **AudioManager** scene that handles the playback.

![dock_quick_view-tab_audio](https://user-images.githubusercontent.com/4536477/165959875-4c52852e-2b0e-48bf-9456-6c26dc108fba.png)

Things to highlight in the screenshot:
* Uncategorized files will be shown in the "Not assigned" group. This are audio files that Popochiu found in the popochiu folder (res://popochiu) and you won't be able to play them with the AudioManager. You can assign a category with the three-vertical-dots-button.
* If you click a row in any other group, it will open the resource (.tres) file associated to it (it is an AudioCue). There you can change some properties like pitch, volume and randomization for both.

  ![dock_quick_view-audio_cue_inspector](https://user-images.githubusercontent.com/4536477/166116674-a9eb8f4e-6fab-4b65-9f48-940a768f5df8.png)

* If you change a value in any of those fields, you can use the ▶️ (play button) and the ⏹️ (stop button) in each row to test your changes and to stop the preview.
* Popochiu uses a set fo prefixes to automatically categorize the files for you: mx_ (for music), sfx_ (for sound effects), vo_ (for voices), and (ui_) for graphic interface sounds.
* New audio files will be automatically scanned if you add them while the Editor is open. But the 🔍 **Search audio files** button is there in case your files doesn't appear.

## Settings tab

Here you can change the transition color when moving between rooms or skipping a cutscene.

![dock_quick_view-tab_settings](https://user-images.githubusercontent.com/4536477/166223014-b090f347-fbfd-47d8-9219-1e1abb5e42a4.png)

# Popochiu core (quick view)

When scripting, Popochiu gives you access to functions that will help you to make an adventure game. Those functions are split between Engine (**E**), Character (**C**), Inventory (**I**), Dialog (**D**), Audio (**A**), Graphic interface (**G**), and Cursor (**Cursor**). The letters are the names you have to use when writting code. Those are Singleton classes you can use in any script.

**Let's see examples of each one:**

* [E. (for Engine)](./(E)-Engine) Is the shortcut for `Popochiu.gd`. It is the system main class, and is in charge of a making the game you build to work.
```gdscript
E.goto_room('FirstFloor')
E.run(['Player: Hi', 'Player: How is it going?'])
E.wait(3)
E.current_room.get_props()
E.runnable(self, 'open_vault', [], 'completed')
```
* [C. (for Character)](./(C)-Character) The shortcut for `ICharacter.gd`. The singleton that you can use to make characters do actions.
```gdscript
C.walk_to_clicked()
C.player_say('My scythe!')
C.get_character('Glottis')
C.character_say('Glottis', 'Ey! Manny')
```
* [I. (for Inventory).](./(I)-Inventory) The shortcut for `IInventory.gd`. Use it to handle the inventory.
```gdscript
I.add_item('Key')
I.add_item_as_active('CeremonialBread')
I.remove_item('Beer')
I.set_active_item('ChewingGum')
```
* [D. (for Dialog).](./(D)-Dialog) The shortcut for `IDialog.gd`. Use it to start branching dialog.
```gdscript
D.show_dialog('Welcome')
D.show_inline_dialog(['Yes', 'Nope', "Don't know..."])
```
* [A. (for Audio).](./(A)-Audio) The shortcut for `AudioManager.gd`. Use it to play music and sounds.
```gdscript
A.play('sfx_open_door')
A.play_music('mx_shop')
A.change_cue_pitch('sfx_alarm', 2.1)
```
* [G. (for Graphic interface).](./(G)-Graphic-Interface) The shortcut for `IGraphicInterface.gd`. Use it to show or hide elements in the graphic interface.
```gdscript
G.hide_interface()
G.show_history()
G.show_inventory()
```
* [Cursor. (for the mouse pointer).](./(Cursor)-Mouse-pointer) The shortcut for `Cursor.tscn`. Use it to show or hide the mouse pointer.
```gdscript
Cursor.set_cursor(Cursor.Type.WAIT)
Cursor.toggle_visibility(false)
Cursor.block()
```