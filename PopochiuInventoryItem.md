![icon_inventory_item-x4](https://user-images.githubusercontent.com/4536477/168418969-0231ef4c-864d-4ba0-846c-c9ca3be2b86d.png)

# Description

An object the player can grab and use in Props, Hotspots, characters and other inventory items.



# Inspector

_Nothing here yet_.



# Properties

## Signals

* **description_toggled(** `String description` **)**. _TODO_.
* **selected(** `PopochiuInventoryItem item` **)**. _TODO_.

## Export

* **description** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*. *Default* `''`. _TODO_.
* **stack** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `false`. _TODO_.
* **script_name** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*. *Default* `''`. _TODO_.
* **cursor**. *[Cursor](.//(Cursor)-Mouse-pointer#enumerations)*. *Default* `Cursor.NONE`. _TODO_.

## Public

* **amount** *[int](https://docs.godotengine.org/en/stable/classes/class_int.html)*. *Default* `1`. Not in use yet.
* **in_inventory** *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)*. *Default* `false`. _TODO_.

## Private

_Nothing here yet_



# Methods

## Virtual

* **on_interact()** *void*

  _TODO_.

* **on_look()** *void*

  _TODO_.

* **on_item_used(** `item: PopochiuInventoryItem` **)** *void*

  _TODO_.

* **on_added_to_inventory()** *void*

  _TODO_.

* **on_discard()** *void*

  _TODO_.


## Public

_Nothing here yet._

## Set and get

* **set_in_inventory(** `value: bool` **)** *void*

  _TODO_.

* **get_description()** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*

  _TODO_.


## Private

* **_toggle_description(** `display: bool` **)** *void*

  _TODO_.

* **_on_action_pressed(** `event: InputEvent` **)** *void*

  _TODO_.
