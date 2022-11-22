![icon_region-x4](https://user-images.githubusercontent.com/4536477/168418939-c63eaded-c686-40e1-acb8-fd1868250fef.png)

# Description

Inherits from [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html).

Can trigger events when the player walks on them. Can tint the PC.



# Inspector

_Nothing here yet._



# Properties

## Export

* **script_name** **. *Default* `''`. The identifier of the Region.
* **description** **. *Default* `''`. A description that can be used to show more info about the Region.
* **enabled** **. *Default* `true`. Defines if the Region can trigger behaviors when characters enters or leaves.
* **tint** **. *Default* `Color.white`. The color to aply to the character that enters the Region.

## Public

_Nothing here yet._

## Private

_Nothing here yet._




# Methods

## Virtual

* **on_character_entered(** `chr: PopochiuCharacter` **)** *void*

  _TODO_.

* **on_character_exited(** `chr: PopochiuCharacter` **)** *void*

  _TODO_.


## Public

_Nothing here yet._

## Set and get

* **_set_enabled(** `value: bool` **)** *void*

  _TODO_.


## Private

* **_check_area(** `area: PopochiuCharacter, entered: bool` **)** *void*

  _TODO_.
