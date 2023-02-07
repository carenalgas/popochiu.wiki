# Description

Functions and data for manipulating the mouse cursor. Is the shortcut for **Cursor.gd**, and can be used (from any script) with **Cursor** (E.g. `Cursor.set_cursor(Cursor.Type.TALK)`).

The cursor's appeareance in Popochiu is an [AnimatedSprite](https://docs.godotengine.org/en/stable/classes/class_animatedsprite.html) which animations are linked to a state defined by this class' `enum Type`. It also has a [Sprite](https://docs.godotengine.org/en/stable/classes/class_sprite.html) that will be visible when using another texture as the cursor appeareance (this is the case of showing the active inventory item).

Some things you can do with it:

* Show or hide the cursor.
* Block it or unlock it.
* Set a texture as the image for the cursor.
* Change the cursor to one of the types available by default.

Examples
```
Cursor.toggle_visibility(false) # Hide the cursor
Cursor.block() # The cursor can't change its appeareance
Cursor.set_item_cursor(I.active.texture) # Make the cursor look as the current selected item in the inventory
```

# Properties

## Enumerations

* **Type**

  **NONE** = **0** --- A small cross. ![none](https://user-images.githubusercontent.com/4536477/169551478-82d79297-06c6-4e96-8d33-5d0df70cbabb.png)
  
  **ACTIVE** = **1** --- To show an object has interaction. ![active](https://user-images.githubusercontent.com/4536477/169548856-513cd251-58f7-4458-83fc-1d0e3da4b62a.gif)
  
  **DOWN** = **2** --- An arrow pointing down. ![down](https://user-images.githubusercontent.com/4536477/169550008-17bd8780-bd15-4363-b9cb-33df1d7a9cb1.gif)
  
  **IDLE** = **3** --- The default image. ![idle](https://user-images.githubusercontent.com/4536477/169550308-d37cf80f-b601-4b46-bc1a-dcb753a0793f.png)
  
  **LEFT** = **4** --- An arrow pointing left. ![left](https://user-images.githubusercontent.com/4536477/169550524-3f08bffa-04e6-483b-a702-b7aa8312e5d6.gif)
  
  **LOOK** = **5** --- An eye. ![eye](https://user-images.githubusercontent.com/4536477/169550665-c446fe43-98c3-4bde-a3bc-be2500ae2dbb.png)
  
  **RIGHT** = **6** --- An arrow pointing right. ![right](https://user-images.githubusercontent.com/4536477/169551021-37a16980-19ab-4d3b-85ff-38302f5c7a3f.gif)
  
  **SEARCH** = **7** --- A magnifying glass. ![search](https://user-images.githubusercontent.com/4536477/169551165-a080ee88-31c6-4ef9-8304-949080444aa1.png)
  
  **TALK** = **8** --- A dialog bubble. ![talk](https://user-images.githubusercontent.com/4536477/169551212-3eae00ec-a6ec-44a0-a4c6-44b77279c08c.png)
  
  **UP** = **9** --- An arrow pointing up. ![up](https://user-images.githubusercontent.com/4536477/169551279-74327513-0e46-4bc6-a4b6-75cc5c7ecd9b.gif)
  
  **USE** = **10** --- A pointing hand. ![use](https://user-images.githubusercontent.com/4536477/169551339-253ba95c-dd9a-4c95-9c52-6558ff619e54.png)
  
  **WAIT** = **11** --- An hourglass. ![wait](https://user-images.githubusercontent.com/4536477/169551383-3ff1c778-df06-4d4e-8899-9d62b26f44ad.png)
  

## Public

* **is_blocked** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ If `true` the cursor won't change its appearance.

# Methods

## Public

* **block()** *void*

  Blocks the cursor: `is_blocked = true`.

* **remove_cursor_texture()** *void*

  Hides the texture set by ***set_cursor_texture()*** and shows the default [AnimatedSprite](https://docs.godotengine.org/en/stable/classes/class_animatedsprite.html).

* **scale_cursor(** [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) `factor` **)** *void*

  Scales the [Sprite](https://docs.godotengine.org/en/stable/classes/class_sprite.html) and [AnimatedSprite](https://docs.godotengine.org/en/stable/classes/class_animatedsprite.html) childs of this scene to `factor`. Used by **Popochiu** when the game is scaled based on the viewport size.

* **set_cursor(** [int](https://docs.godotengine.org/en/stable/classes/class_int.html) `type = Type.IDLE`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `ignore_block = false` **)** *void*

  Changes the appearance of the cursor by one of the options (animations) defined in this class' `enum Type`. If `ignore_block` is `true` the cursor texture will change no matter the graphic interface is blocked (that is when, by default, the cursor texture is an hourglass).

* **set_cursor_texture(** [Texture](https://docs.godotengine.org/en/stable/classes/class_texture.html) `texture`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `ignore_block = false` **)** *void*

  Assigns `texture` to a [Sprite](https://docs.godotengine.org/en/stable/classes/class_sprite.html) that will replace the default [AnimatedSprite](https://docs.godotengine.org/en/stable/classes/class_animatedsprite.html) to show a texture as the cursor. If `ignore_block` is `true` the cursor texture will change no matter the graphic interface is blocked (that is when, by default, the cursor texture is an hourglass).

* **toggle_visibility(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `is_visible` **)** *void*

  If `is_visible` is `true` then the cursor will be visible. Otherwise it will be hidden.

* **unlock()** *void*

  Unlocks the cursor: `is_blocked = false`.
