![icon_prop-x4](https://user-images.githubusercontent.com/4536477/168418903-21c7ba07-63f4-4d7e-b2d0-cb817aa0cb33.png)

# Description

Visual elements in the Room that can have interaction.



# Editor

Inherits from [PopochiuClickable](./PopochiuClickable).

When selecting a Prop in the scene tree (Scene dock), Popochiu will enable two buttons in the Canvas menu: Baseline and Walk to point. This can be used to select the nodes that allow to modify the position of each node.

![canvas_baseline_walk_to_point](https://user-images.githubusercontent.com/4536477/203325431-c926974f-f4aa-470d-b51a-25a7844b6ccd.png)



# Signals

* **linked_item_removed(** `PopochiuInventoryItem node` **)**.
* **linked_item_discarded(** `PopochiuInventoryItem node` **)**.



# Properties

## Export

* **texture** *[Texture](https://docs.godotengine.org/en/stable/classes/class_texture.html)*. *Default* `null`. _TODO_
* **frames** *[int](https://docs.godotengine.org/en/stable/classes/class_int.html)*. *Default* `1`. _TODO_
* **current_frame** *[int](https://docs.godotengine.org/en/stable/classes/class_int.html)*. *Default* `0`. _TODO_
* **link_to_item** *[String](https://docs.godotengine.org/en/stable/classes/class_string.html)*. *Default* `''`. _TODO_

## Public

_Nothing here yet_.

## Private

* **_sprite** *[Sprite](https://docs.godotengine.org/en/stable/classes/class_sprite.html)*. *Default* `$Sprite`.




# Methods

## Virtual

* **on_linked_item_removed()** *void*.

  _TODO_.
* **on_linked_item_discarded()** *void*.

  _TODO_.

## Public

* **change_frame(** `new_frame: int` **)** *void*

  _TODO_. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

## Set and get

* **set_texture(** `value: Texture` **)** *void*

  _TODO_.

* **set_frames(** `value: int` **)** *void*

  _TODO_.

* **set_current_frame(** `value: int` **)** *void*

  _TODO_.


## Private

* **_on_item_added(** `item: PopochiuInventoryItem, _animate: bool` **)** *void*

  _TODO_.

* **_on_item_removed(** `item: PopochiuInventoryItem, _animate: bool` **)** *void*

  _TODO_.

* **_on_item_discarded(** `item: PopochiuInventoryItem` **)** *void*

  _TODO_.

