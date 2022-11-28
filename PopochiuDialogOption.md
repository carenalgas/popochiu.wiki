# Description

Inherits [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html).

Class for manipulating a single dialog option.



# Properties

## Export

* **always_on** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether this option should be rendered always as not already selected.
* **disabled** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether this option is disabled. If `true`, the option won´t be rendered.
* **id** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. The identifier of the option used in scripts.
* **text** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. The text to show on screen for the option.
* **visible** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `true`. Whether this option is visible.

## Public

* **used** [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html). *Default* `false`. Whether the option was already selected. If `true`, then the option's `text` will be shown darker in the options menu so players know they already clicked that option.
* **used_times** [int](https://docs.godotengine.org/en/stable/classes/class_int.html). *Default* `0`. The number of times this options has been clicked.

## Private

Nothing here yet.



# Methods

## Virtual

Nothing here yet. 


## Public

* **turn_off()** *void*

  Makes the option invisible.

* **turn_off_forever()** *void*

  Disables the option.

* **turn_on()** *void*

  Makes the option visible. Won´t work if the option is `disabled`.



## Set and get

* **set_id(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `value` **)** *void*

  Sets `value` to the `id`, `script_name` and `resource_name` properties.


## Private

Nothing here yet.