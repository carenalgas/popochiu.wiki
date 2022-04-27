# Installation

### Get Godot
Popochiu works on Godot 3.3 and later versions.
> This steps are for a Windows setup and a new Godot user.
1. Download the latest version of the engine [here](https://godotengine.org/download).
2. Unzip the file and open the **.exe** file.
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
5. You'll see the Popochiu dock at the right.

# Popochiu dock (quick view)

![installation-first_time_dock](https://user-images.githubusercontent.com/4536477/165502070-0a90a65b-20bd-4224-a918-24751e59c7ab.png)

## Main tab
Shows the ![room](https://user-images.githubusercontent.com/4536477/165503374-7c54c91f-cb93-4e6a-a33e-814a77e4f499.png) Rooms, Characters, Inventory items and Dialog trees in your game. You can think of it as the hub for your project. In each group you'll see a button to create the corresponding scene for each type (in the screenshot above, to see those buttons one have to click the group header).

![dock_quick_view-tab_main](https://user-images.githubusercontent.com/4536477/165510846-987e071b-904b-4be6-bb59-105c3eeac8c4.png)

Some actions to highlight here:

* To go to the folder (in the **FileSystem** dock) where the files for each object are placed, click the corresponding row. In the screenshot, the **Beetle** character shows this.
* Click the 🎬 icon to open the object's scene file (**.tscn**) in the Editor.
* Use the three vertical dots button to open the actions menu for each type. Some actions will appear for specific objects, but others are common to everyone:
  * 🗑️ Remove the object from Popochiu's core (this will make it unavailable). This option allows you to delete all the files in the system too!
  * If an object is found but is not available in Popochiu's core, the _**Add to Popochiu**_ will be enabled to allow you to add it to it.
  * The ❤️ option defines the room that will load first when running the project (_**F5**_). In the screenshot, the **Lobby** is the main scene. This option will appear only for rooms.
  * That 🔑 in the **Usb** inventory item indicates that it will be added to the inventory when the game starts. You can toggle this using the option that will appear only for this objects.

## Room tab

![dock_quick_view-tab_room](https://user-images.githubusercontent.com/4536477/165507677-96cf3886-5e69-4c73-9df2-87219bff26b4.png)

Shows you the nodes in a specific Room grouped by Props, Hotspots, Regions and Points. We will see this in detail later.

## Audio tab

To do...


