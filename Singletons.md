Popochiu gives you access to global functions and properties that will help you to make an adventure game. In Godot this are known as [Singletons](https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html).

Those are split between this main classes: Engine ([E](./Popochiu)), Room ([R](./IRoom)), Character ([C](./ICharacter)), Inventory ([I](./IInventory)), Dialog ([D](./IDialog)), Audio ([A](./IAudio)), Graphic interface ([G](./IGraphicInterface)), and Cursor ([Cursor](./Cursor)).

Each letter is the shortcut you have to use when writting code, and a list of properties and functions will appear when you write the letter followed by a dot (.).

This are the Popochiu singletons:

- [E. (for Engine)](./Popochiu) - The shortcut for **Popochiu.gd**. It is the system main class, and is in charge of making the game to work.
- [R. (for Room)](./IRoom) - The shortcut for **IRoom.gd**. Use it to access objects in the current room; or to access to data from other rooms.
- [C. (for Character)](./ICharacter) - The shortcut for **ICharacter.gd**. Use it to make characters do actions.
- [I. (for Inventory).](./IInventory) - The shortcut for **IInventory.gd**. Use it to handle the inventory.
- [D. (for Dialog).](./IDialog) - The shortcut for **IDialog.gd**. Use it to start branching dialog.
- [A. (for Audio).](./IAudio) - The shortcut for **IAudio.gd**. Use it to play music and sounds.
- [G. (for Graphic interface).](./IGraphicInterface) - The shortcut for **IGraphicInterface.gd**. Use it to show or hide elements in the graphic interface.
- [Cursor. (for the mouse pointer).](./Cursor) - The shortcut for **Cursor.tscn**. Use it to show or hide the mouse pointer, or change its appearance.
