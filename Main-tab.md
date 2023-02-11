![Main tab](images/main_tab.png)
<!-- ![Main tab](https://user-images.githubusercontent.com/4536477/218082858-23592bba-7d49-4bd5-87eb-41643585730e.png) -->



# What can you do here?

Here you will be able to see, create and delete the rooms, characters, inventory items and dialog trees of your game.

In each row you can use the following buttons to:

<!-- ![main_tab-row_buttons](https://user-images.githubusercontent.com/4536477/218155912-7327cda0-6d75-46e6-9d8d-b7161ca509a0.png) -->
![Main tab row buttons](./images/main_tab-row_buttons.png)

From left to right:

- 🎬 Opens the Object's scene in the Editor,
- 📜 opens its script,
- 📦 opens its Resource file in the Inspector,
- ⚙️ opens the script of the Object's state (where you define the properties to store, or load, when saving, or loading, the game),
- 🚦 and shows the context menu for this Object.

To go to the folder (in the **FileSystem** dock) where the files for each object are placed, click each object's row.



# The context menu

## Shared actions

<!-- ![main_tab-context_shared](https://user-images.githubusercontent.com/4536477/218155938-65f71fbe-84e1-4637-9bb4-3db49625ab03.png) -->
![Main tab shared context options](./images/main_tab-context_shared.png)

To remove (🗑️) the Object from Popochiu's core (this will make it unavailable in the game). Click on the context menu button (three-vertical-dots) and then click on the **_Remove_** option. A popup will appear, and there you'll be asked if you want to delete all the files in the system too!

If an Object is found in the project, but it is not available in Popochiu's core, the **_Add to Popochiu_** will be enabled to allow you to add said Object to the game.

## Rooms

<!-- ![main_tab-context_room](https://user-images.githubusercontent.com/4536477/218156573-f78fc6e0-9e00-4976-ba40-0580120c308d.png) -->
![Main tab - Room context options](images/main_tab-context_room.png)

The **❤️ Set as Main scene** option defines the room that will load first when running the project (_**F5**_).

## Characters

<!-- ![main_tab-context_character](https://user-images.githubusercontent.com/4536477/218156593-27d7538e-71a3-4b23-a195-01ed2da707fd.png) -->
![Main tab - Character context options](images/main_tab-context_character.png)

The **![PC icon](images/icon_player_character.png) Set as Player Character** option defines the character that will be controlled by players when running the game. By default Popochiu will make the first character created in the project to be the player-controlled character.

## Inventory items

<!-- ![main_tab-context_item](https://user-images.githubusercontent.com/4536477/218156614-d6ffa5e1-46d3-4624-a817-02d7b1a837bf.png) -->
![Main tab - Inventory item context options](images/main_tab-context_item.png)

The **![Start with it icon](images/icon_inventory_item_start.png) Start with it** option switches the item to be added to the inventory when the game starts. This could be useful while testing your game.
