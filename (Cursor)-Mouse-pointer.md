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
* **ACTIVE = 0** --- ⌛ coming soon...
* **DOWN = 0** --- ⌛ coming soon...
* **IDLE = 0** --- ⌛ coming soon...
* **LEFT = 0** --- ⌛ coming soon...
* **LOOK = 0** --- ⌛ coming soon...
* **RIGHT = 0** --- ⌛ coming soon...
* **SEARCH = 0** --- ⌛ coming soon...
* **TALK = 0** --- ⌛ coming soon...
* **UP = 0** --- ⌛ coming soon...
* **USE = 0** --- ⌛ coming soon...
* **WAIT = 0** --- ⌛ coming soon...