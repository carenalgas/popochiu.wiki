![02-dock_quick_view-05-popochiu_settings](https://user-images.githubusercontent.com/4536477/216587909-ba7632e5-4f74-45e7-9fac-bd1b83bb756a.png)

# What can you do here?

- **Graphic Interface**: Drag or load a `.tscn` file here to replace the default graphic interface of the plugin. ⚠️ If you do so, you'll have to build ALL the interface. You can connect to signals in [G](./IGraphicInterface) to know when a component of the UI is requested.
- **Transition Layer**: Drag or load a `.tscn` file here to replace the default graphic interface of the plugin.
- **Skip Cutscene Time**: Define the time it will take to skip a cutscene when players press ESC.
- **Text Speeds**: The options to set text speeds. This are in seconds, and represent how long it will take for each character to appear.
  > Players can switch between this values while playing
- **Auto Continue Text**: Wheter the texts will continue to the next one once their animation finishes, or if players will have to press click to do so.
  > Players can switch this while playing
- **Inventory limit**: The max number of items players will be able to put in the inventory.
- **Inventory Always Visible**: Wheter the inventory will be always visible, or players will have to do something to make it appear.
- **Toolbar Always Visible**: Wheter the toolbar (in-game settings) will be always visible, or players will have to do something to make it appear.
- **Fade Color**: The color to which the screen goes when moving between rooms or skipping a cutscene.
- **Scale GUI**: Wheter the Graphic Interface should scale to match the game size. The default graphic interface is created on a 320x180 resolution.
- **Max Dialog Options**: The number of dialog options to show before showing a scroll bar to render those that exceed this limit.