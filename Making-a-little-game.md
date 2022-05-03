> ***TODO: Put a GIF (or a couple of GIFs) showcasing the result of this implementation.***

We're going to create a little game where the player character (PC) can:
- move from one room to another,
- make interaction with props and hotspots,
- put an item in the inventory and then use it on a prop,
- talk to another character.

# Create your first Room
In the Popochiu dock, click on the **+ Create room** button. If you don't see the button, click on the ![icon_room](https://user-images.githubusercontent.com/4536477/166442979-326d9fce-2403-479a-acde-b42ae00c88d7.png) **Rooms** category (that is the light-blue-rectangle-shape-header).

![03-making_little_game-01-create_room](https://user-images.githubusercontent.com/4536477/166439942-fd4908f0-ce83-43d0-a564-b94f4cce0874.png)

A popup will appear. Because this is our first room, we will mark the checkbox that asks us if we want to make this the main scene of our project (that is the scene that Godot will open when running the project (**F5** keyboard shortcut in Windows)).

![03-making_little_game-02-create_room_popup](https://user-images.githubusercontent.com/4536477/166440155-71ae47f4-fcfe-41ec-a43e-4e74ddf9e691.png)

> Popochiu will create 3 files:
> - The **Room101.tscn** file is the one that will contain all the Nodes for the room and that will be rendered on screen.
> - The **Room101.gd** file is the script we will use to define behavior for the room (not its individual elements).
> - The **Room101.tres** file is a Godot [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) Popochiu uses to know that the room exists. 🤓 _Those are stored in the ***rooms*** [export variable](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html) of **Popochiu.gd**_. 🤓

Click the **OK** button. Popochiu will automatically open the **.tscn** we will use to put elements in our room. In the **Scene** panel you should see something like this.

![03-making_little_game-03-room_101_scene_tree](https://user-images.githubusercontent.com/4536477/166440334-8dbfdb27-db9e-442e-b5d0-d8999c90607d.png)

The basic elements every Popochiu room has are:
- **Props**: will be the visual elements of our room (some will have interaction).
- **Hotspots**: areas players can interact with.
- **Regions**: areas that will trigger an action once the PC enters or leaves them.
- **Points**: [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) nodes one can use to make the PC move to.
- **WalkableAreas**: the [Navigation2D](https://docs.godotengine.org/en/stable/classes/class_navigation2d.html) that defines the area Godot will use to make our character move through the room.

In the **FileSystem** panel you should see something like this:

![03-making_little_game-04-room_101_filesystem](https://user-images.githubusercontent.com/4536477/166445657-4239c1d2-1a4c-49ae-b0e2-03fc2b130bf6.png)

## Adding visual elements

Now lets add some _Props_ to our room. When you open a _Popochiu Room_ in the Editor the Room tab is autoselected in the dock. Because the room we just created was automatically opened, the Room tab should now be selected. Click on the ![icon_prop](https://user-images.githubusercontent.com/4536477/166449207-ccef669f-a041-46bc-bdd3-8534565df644.png) **Props** category, and then click the **+ Create prop** button.

![03-making_little_game-05-create_prop](https://user-images.githubusercontent.com/4536477/166449307-61dd4b90-02df-4b62-a3ed-89e0cfbce59d.png)

The popup to create a **Prop** appears. This will be the background image of our 101 room, so it won't has interaction. Give a name to the **Prop** (in this case Bg, a short version of Background), and then click **OK**.

![03-making_little_game-06-create_prop_popup](https://user-images.githubusercontent.com/4536477/166450177-bce8293b-1bd2-40d3-883f-778b4cfc51e2.png)

Now the scene tree in the **Scene** panel should show our **Bg** prop.

![03-making_little_game-07-room_101_scene_tree](https://user-images.githubusercontent.com/4536477/166450380-68bbf25a-49c9-4263-ab95-2532745d160b.png)

We have to assign a texture (image) to our background. To do so, open the **Props** folder (Popochiu created this for us to place some of the assets related to the Room101 props) by right clicking it in the **FileSystem** panel and then selecting **Open in File Manager**.

![03-making_little_game-08-open_room_101_props_folder](https://user-images.githubusercontent.com/4536477/166450855-e1e93c9c-7637-42f8-b161-e62e76233b81.png)

> If you don't see the Props folder, just minimize and restore the Godot window.





