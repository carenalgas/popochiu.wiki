# Aseprite Importer

This tool enables a smooth workflow for the creation of graphical elements in the game.  
The main goal is to integrate with Aseprite in a way that promotes quick iterations, starting from a visual draft and evolving game scripting and graphics together as things take shape.

The importer is automatically available when you activate Popochiu plugin.

> **Note**: this tool is currently available for [PopochiuCharacter](./PopochiuCharacter.md) objects only, but will soon be extended to [Rooms](./PopochiuRoom.md]/[Props](./PopochiuProp.md) and [Inventory items](./PopochiuInventoryItem.md).

## Aseprite file format

The plugin works by reading [tags](https://www.aseprite.org/docs/tags/) from a properly organized Aseprite source file.  
A picture is worth a thousand words, so please take a look at the following image:

![Aseprite source file example](./images/aseprite_importer-source_file_example.png "Aseprite source file example")

The first thing to mention is that a single file contains all animations for the character, identified by tags (_marker 1_). Each tag name will be used to create a single animation named accordingly in Popochiu.  
Your file can also be organized in layers (_marker 2_). Layer names are completely up to you and you may create as many as you like. The importer has an option to import only visible layers, that's useful if you have reference or background layers that you don't want to be part of your sprite.

Back to the tags, you can name them whatever you want, but to get the most out of this functionality, stick to the following conventions:

### Case style

Use `snake_case` to name your animations (bad: `LimpingWalk`, good: `limping_walk`). If you prefer to use other formats, be warned that **tags names will be converted to lowercase before creating animations**, so don't rely on case sensitivity to differentiate between animations!

### Reserved animation names

The engine will automatically recognize the following reserved names and use them properly: `idle`, `walk`, `talk`, `grab`. All of them take for granted the character is facing right and it will be flipped to the left and used for up and down directions too.


### Directional suffixes

The engine supports directional suffixes for eight possible directions (up, up-left, left, down-left, down, etc). The complete list of suffixes is `_u`, `_ur`, `_r`, `_dr`, `_d`, `_dl`, `_l`, `_ul`. Every animation you want to create (not just the reserved ones) can be made direction-aware by creating it with the right suffixes.  

For example, to create a walk animation that supports the four main directions, you create `walk_u`, `walk_d`, `walk_r` and `walk_l`. If you don't create `walk_l`, `walk_r` will be automatically flipped.

### Single animation file

If a file contains no tags, it will be imported as a single animation named `default`.

### Multiple source files

If you are in the need, you may want to separate your character animations over different source files. This is feasible, but keeping everything in a single file is the best option to speed up development by a great amount.  
The plugin allows you to set a single source file at a time, so if you have multiple sources, you have to constantly switch between source files, losing your preferences in the process. In addition, you have to trade the ability to reset all animations off for an incremental import (see below).

## Importer settings

The Aseprite Importer exposes its configuration under the **Popochiu -> Import** sections in both the **Editor Settings** and the **Project Settings**.

### Editor Settings

Among the Editor Settings contain those configurations that may change between team members local development environment, like the Aseprite command path, or that have no meaning at project-level.

![Editor Settings](./images/aseprite_importer-settings-es.png "Editor Settings")

> **Note**: In Popochiu 1.x, all the settings are "Project Settings". If you're working with 1.x release on Godot 3, you can find the following settings under the next section.

#### Command Path

This is the single most important setting to make the plugin work. On Windows, this field **must** contain the full path to Aseprite executable (having the command in `PATH` won't work due to some Godot limitations on command execution under Windows). In *nix systems (Linux and MacOS), you can choose to provide the Aseprite command (if in `PATH`) or the full path, as you prefer.  
Anyways the plugin will check for the correct execution of the command before initializing itself. If something goes wrong, the output panel will give useful information to fix the problem.

#### Remove JSON file

When Aseprite is invoked by the importing procedure, it generates a JSON file with metadata that is necessary to complete the job. This file is then useless and can be safely erased, most of all if you are versioning your code (you are, aren't you?!). If for some reason you want to keep the output file, just unflag this setting.

### Project Settings

Among the Project Settings you'll find settings more pertaining the project, thay you may want to share with your team. They mostly impact the importing workflow, setting sensible defaults for each instance of the plugin.

![Project Settings](./images/aseprite_importer-settings-ps.png "Project Settings")

> **Note**: since Godot 4, Project Settings have an "Advanced Settings" filter. Plugins can't declare their settings as _basic_, so please make sure you have the upper left toggle _activated_ or you won't see Popochiu's settings section.

#### Import Animation by Default

When the source file is scanned, a list of the contained tags is populated. For each element in the list, you can choose if you want that tag imported or not. This is useful if you have half-baked animations or reference tags of some sort. When this setting is flagged, all new animations in the list will be automatically flagged as "to be imported". When this setting is off, they will be flagged as "not to be imported".

#### Loop Animation by Default

When the source file is scanned, a list of the contained tags is populated. For each element in the list, you can choose if you want that animation to loop or if it has to be run a single time. Animations like talk or walk are usually looping, but animations specific for cutscenes or special cases may be single runs. When this setting is flagged, all new animations in the list will be automatically flagged as "looping". When this setting is off, they will be flagged as "non-looping".

#### Wipe old Animations

This is the default value for the option with the same name that appears in the importer interface (see below for more information). Set this as you prefer so you don't have to do it all the times, depending on your workflow.

## Importer interface

The importer tool is visible in the inspector, when you select a [PopochiuCharacter](./PopochiuCharacter.md) object, opening the related scene.

![Aseprite importer](./images/aseprite_importer-activate_importer.png "Aseprite importer")

You will not see the importer when you select a character instance in a specific room. To see the importer, edit the character scene.

> **Note**: for the importer to work, a character must have an [AnimationPlayer](https://docs.godotengine.org/en/3.6/classes/class_animationplayer.html) node, named `AnimationPlayer` alongside its `Sprite` node. This is automatically done by Popochiu from version 1.10 and above. If you created characters with previous versions of Popochiu, just add an [AnimationPlayer](https://docs.godotengine.org/en/3.6/classes/class_animationplayer.html) node to them to activate the plugin.

> **Note**: if any error occurs when the plugin start (for example if there are problems with the Aseprite command or missing dependencies in the scene tree), a warning will be visualized in place of the plugin. Head to the Output Panel to learn how to fix the error.

![Aseprite importer interface](./images/aseprite_importer-importer_interface.png "Aseprite importer interface")

When you select your [PopochiuCharacter](./PopochiuCharacter.md) node, you should see this interface in the node inspector, right after the script variables section.

Use **Aseprite file** field (_1_) to select the source file. When you do this, the plugin automatically scans the file and lists every tag found (_2_) (or none if the file is a single animation with no tags).

For each tag that is found and listed, two flags are available (_3_): **Import this animation** and **Set the animation as looping**. Deactivating them can prevent a specific animation to be imported or set the animation as a single-run.

The **Rescan** button on top allows you to refresh the tags list if you make any changes. It will be your quick-iteration best friend! Rescanning the tags will **not** overwrite the preferences you already selected for each tag. It will anyway update the frame count references for each animation, get rid of animations that are no more available and add new ones.

> **Note**: you **must** rescan your source file if you change the frame count for already available animations!

In the **Options** dropdown (_4_), you can set some parameters for the importer:

* **Output Folder**: This refers to the folder in which the **TextureAtlas** PNG file will be created. If unset, it defaults to the same folder as the scene, but a good rule of thumb is to create a `Sprites` folder or similar. This habit will be especially useful when the plugin will be extended to the Rooms, since in the rooms, a different atlas will be created _for each prop_, so the risk is to clutter the scene folder with too many PNG files.
* **Output File Name**: If empty, this will default to the Aseprite original source file name. Should you want to select a different file name for your atlas, specify it here.
* **Only visible layers**: This flag allows you to ignore hidden layers. Useful if you have reference layers or backgrounds that you don't want to appear in your sprite. Remember to hide those layers before saving the source file.
* **Wipe old animations**: When flagged, all the animations already imported for a Character will be wiped before re-importing them.  
  You typically want to keep this setting flagged when you are iterating over a character's graphics and you want to make sure that if you move or rename animations, every possible leftover is removed and the final result is always coherent with the source file, 1-on-1.  
  You typically want to unflag this when you are working with multiple source files for a single character, and you want to import animation from a file without getting rid of the animations you have already imported before.
  Beware that animations with the same name will **always** be overwritten. If you keep this setting unflagged and you have leftover animations saved for a character you will need to remove them by hand.

All of the preferences mentioned so far are automatically saved with the [PopochiuCharacter](./PopochiuCharacter.md) node, so you don't have to select them over and over.  
If for some reason you want to completely reset the Importer anew, just use the **Reset preferences** button at the very bottom (confirmation required).

Finally, if everything is set up correctly, you can hit the **Import** button. The importer will do its magic (beware: very large files with hundreds to thousands of frames will take a while to load). When the procedure is over a popup message will report the status and processed tags count and you will find all your animations in the [AnimationPlayer](https://docs.godotengine.org/en/3.6/classes/class_animationplayer.html) of your character.

All reserved animations (`idle`, `walk`, `talk`, `grab`) will automagically be available in your game and used by the engine.  
You can use `play_animation()` method to play any other animation by passing its name (without directional suffixes) as a parameter.
