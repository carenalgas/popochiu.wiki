![icon_dialog-x4](https://user-images.githubusercontent.com/4536477/168418980-6ea4baff-dad6-4a47-a2ec-c71bda409de5.png)

# Description

Inherits [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html).

Creates dialogs with options.



# Properties

## Export

* **options** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html). *Default* `[]`. Array of [PopochiuDialogOption](./PopochiuDialogOption). This are the options that are shown on screen when the dialog is running.
* **script_name** [String](https://docs.godotengine.org/en/stable/classes/class_string.html). *Default* `''`. The identifier of the dialog used in scripts.

## Public

Nothing here yet.

## Private

Nothing here yet.



# Methods

## Virtual

> 🤓 For a detailed and exemplified description of all the virtual methods of this class, go to the [Your scripts > Dialog](./Dialog#methods) page.

* **on_start()** *void*

  Use it to define custom behaviors before the dialog starts. ⚠️ You have to use a yield in this method in order to make the dialog to work properly.

* **option_selected(** [PopochiuDialogOption](./PopochiuDialogOption) `opt` **)** *void*

  Called when a dialog option is clicked. The `id` property in `opt` can be used to check which was the option selected.

## Public

* **get_option(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `opt_id` **)** *[PopochiuDialogOption](./PopochiuDialogOption)*

  Returns the [PopochiuDialogOption](./PopochiuDialogOption) which `id` is equal to `opt_id`.

* **start()** *void*

  Starts the dialog by showing the list of options in a menu that is rendered on the bottom of the screen. Then it yields until the `dialog_finished` signal from [IDialog](./(D)-Dialog) is triggered.

* **stop()** *void*

  Finishes the dialog (which makes the menu with the options to disappear) by triggering the `dialog_finished` signal from [IDialog](./(D)-Dialog).

* **turn_off_options(** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) `ids` **)** *void*

  Disables each [PopochiuDialogOption](./PopochiuDialogOption) which `id` property matches each of the values in the `ids` array.

* **turn_off_forever_options(** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) `ids` **)** *void*

  Disables forever each [PopochiuDialogOption](./PopochiuDialogOption) which `id` property matches each of the values in the `ids` array. This means that each of those options cannot be enabled by code again.

* **turn_on_options(** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) `ids` **)** *void*

  Enables each [PopochiuDialogOption](./PopochiuDialogOption) which `id` property matches each of the values in the `ids` array.

## Set and get

* **set_options(** [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) `value` **)** *void*

  Creates a [PopochiuDialogOption](./PopochiuDialogOption) each time an element is added to `options` using Godot´s Inspector.

## Private

* **_on_option_selected(** [PopochiuDialogOption](./PopochiuDialogOption) `opt` **)** *void*

  This makes an option to be selected when clicked. It marks `opt` as `used` and adds 1 to its `used_times` property, then makes `opt` to be the value of the `selected_option` property in [IDialog](./(D)-Dialog), and finally sends `opt` to `option_selected()`.

* **_show_options()** *void*

  Emits the signal that will make this dialog options to appear on screen and connects to the `option_selected` signal on each of those [PopochiuDialogOption](./PopochiuDialogOption).
