![icon_region-x4](https://user-images.githubusercontent.com/4536477/168418939-c63eaded-c686-40e1-acb8-fd1868250fef.png)

# Description

Inherits from [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html).

Can trigger events when the player walks on them. Can tint the PC.



# Properties

## Export

* **description** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. A description that can be used to show more info about the Region.
* **enabled** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `true`. Defines if the Region can trigger behaviors when characters enters or leaves.
* **script_name** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. The identifier of the Region used in scripts.
* **tint** [Color](https://docs.godotengine.org/en/stable/classes/class_color.html). *Default* `Color.white`. The color to aply to the character that enters the Region.

## Public

Nothing here yet.

## Private

Nothing here yet.



# Methods

## Virtual

> 🍑 For a detailed and exemplified description of all the virtual methods of this class go to the [Your scripts > Region](./Region#methods) page.

* **on_character_entered(** [PopochiuCharacter](./PopochiuCharacter) `chr` **)** *void*

  Called when a `chr` ([PopochiuCharacter](./PopochiuCharacter)) enters the region.

* **on_character_exited(** [PopochiuCharacter](./PopochiuCharacter) `chr` **)** *void*

  Called when a `chr` ([PopochiuCharacter](./PopochiuCharacter)) leaves the region.


## Public

Nothing here yet.

## Set and get

* **_set_enabled(** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `value` **)** *void*

  Enables or disables the region, updating also the `monitoring` property inherited from [Area2D](https://docs.godotengine.org/en/stable/classes/class_area2d.html) to `value`.


## Private

* **_check_area(** [PopochiuCharacter](./PopochiuCharacter) `area`, [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) `entered` **)** *void*

  Verifies if the object that entered or exited this node is a [PopochiuCharacter](./PopochiuCharacter). If `true`, the corresponding method is called: `on_character_entered` or `on_character_exited` respectively.
