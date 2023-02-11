![Settings](./images/settings.png)



# Things to know

This [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) is created based on **PopochiuSettings.gd**.



# What can you do here?

- **Graphic Interface** ([PackedScene](https://docs.godotengine.org/en/stable/classes/class_packedscene.html)): Drag or load a `.tscn` file here to replace the default graphic interface of the plugin. ⚠️ If you do so, you'll have to build ALL the interface. You can connect to signals in [G](./IGraphicInterface) to know when a component of the UI is requested.
- **Transition Layer** ([PackedScene](https://docs.godotengine.org/en/stable/classes/class_packedscene.html)): Drag or load a `.tscn` file here to replace the default scene that will handle transitions.
- **Skip Cutscene Time** ([float](https://docs.godotengine.org/en/stable/classes/class_float.html)): Define the time it will take to skip a cutscene (`E.run_cutscene([])`) when players press ESC.
- **Text Speeds** ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html) [ [float](https://docs.godotengine.org/en/stable/classes/class_float.html) ] ): The options to set text speeds. This are in seconds ([float](https://docs.godotengine.org/en/stable/classes/class_float.html)), and represent how long it will take for each character to talk.
  > Players can switch between this values while playing
  ![Text speed icons](images/settings-text_speeds.png)
- **Default Text Speed** ([int](https://docs.godotengine.org/en/stable/classes/class_int.html)): Defines the index in the `text_speeds` [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) that will be used as the default text speed.
- **Auto Continue Text** ([bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)): Wheter the texts will continue to the next one once their animation finishes (`true`), or if players will have to press click to do so (`false`).
  > Players can switch this while playing
  ![Text continue icons](images/settings-text_continue_mode.png)
- **Use translations** ([bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)): Whether the game sould call [Object.tr()](https://docs.godotengine.org/en/stable/classes/class_object.html#class-object-method-tr) when getting the texts to show in the game. Check it if you are planning to add localization for your game. ⚠️ For this to work, dialog lines and object descriptions will have to have the localization code instead of the literal text. ⚠️
- **Items On Start** ([Array](https://docs.godotengine.org/en/stable/classes/class_array.html) [ [String](https://docs.godotengine.org/en/stable/classes/class_string.html) ] ): An array with the `script_name` of the inventory items that will be added to the inventory when the game starts. Use the **![Start with it icon](images/icon_inventory_item_start.png) Start with it** menu option in the Invenotry item's context menu in the [Main tab](./Main-tab) to safely modify this.
- **Inventory limit**: The max number of items players will be able to put in the inventory.
- **Inventory Always Visible**: Wheter the inventory will be always visible, or players will have to do something to make it appear.
- **Toolbar Always Visible**: Wheter the toolbar (in-game settings) will be always visible, or players will have to do something to make it appear.
- **Fade Color**: The color to which the screen goes when moving between rooms or skipping a cutscene.
- **Scale GUI**: Wheter the Graphic Interface should scale to match the game size. The default graphic interface is created on a 320x180 resolution.
- **Max Dialog Options**: The number of dialog options to show before showing a scroll bar to render those that exceed this limit.