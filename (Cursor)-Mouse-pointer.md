# Description

Functions and data for manipulating the mouse cursor. Is the shortcut for **Cursor.gd**, and can be used (from any script) with **Cursor** (E.g. `Cursor.set_cursor(Cursor.Type.TALK)`).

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
* **is_blocked** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_

# Methods
* **block()** _void_

  ⌛ coming soon...

* **remove_item_cursor()** _void_

  ⌛ coming soon...

* **set_cursor(**`type: int = Type.IDLE`**)** _void_

  ⌛ coming soon...

* **set_item_cursor(**`texture: Texture`**)** _void_

  ⌛ coming soon...

* **toggle_visibility(**`is_visible: bool`**)** _void_

  ⌛ coming soon...

* **unlock()** _void_

  ⌛ coming soon...


# Enumerations

enum **Type**

* **NONE = 0** --- ⌛ coming soon...
* **ACTIVE = 1** --- ⌛ coming soon...
* **DOWN = 2** --- ⌛ coming soon...
* **IDLE = 3** --- ⌛ coming soon...
* **LEFT = 4** --- ⌛ coming soon...
* **LOOK = 5** --- ⌛ coming soon...
* **RIGHT = 6** --- ⌛ coming soon...
* **SEARCH = 7** --- ⌛ coming soon...
* **TALK = 8** --- ⌛ coming soon...
* **UP = 9** --- ⌛ coming soon...
* **USE = 10** --- ⌛ coming soon...
* **WAIT = 11** --- ⌛ coming soon...