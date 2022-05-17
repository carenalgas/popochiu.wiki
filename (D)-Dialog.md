# Description

Use it to start branching dialogs. Is the shortcut for **IDialog.gd**, and can be used (from any script) with **D** (E.g. `D.show_dialog('ChatWithGlottis')`).

Some things you can do with it:

* Start a branching dialog.
* Know when a dialog has finished, or an option in the current list of options is selected.
* Create a list of options on the fly.

Examples
```
D.show_dialog('ConfirmAction')
D.show_inline_dialog(['Yes', 'Nope', "Don't know..."])
D.connect('dialog_finished', self, '_leave_room') # Calls the "_leave_room" method once the current branching dialog has finished
```

# Properties
* **active** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_. `true` if there is a dialog tree currently in excecution.

# Methods
* **show_dialog(**`script_name: String`**)** _void_

  Starts the **PopochiuDialog** identified with `script_name`. The dialog tree will finish when the signal `dialog_finished`, in this same script, is emitted. The list of dialogs in the ***Main dock*** shows the names you can pass to this method in order to start any of those dialog trees.

![idialog-dialog_script_names](https://user-images.githubusercontent.com/4536477/168791094-36abc4a4-90df-4e6b-8bb4-9ef52a292d87.png)

☝️ _Example list of dialogs for the project (in development) Tales of Unsolved Mysteries_

* **show_inline_dialog(**`opts: Array`**)** _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_

  Shows a list of options (like a dialog three would do) and returns a **PopochiuDialogOption.gd** of the selected option.
```GDScript
func on_interact() -> void:
  yield(E.run([
    C.walk_to_clicked(),
    'Player: What should I do with this?'
  ]), 'completed')

  # This Resource is a PopochiuDialogOption.gd
  var opt: Resource = yield(D.show_inline_dialog([
    'Move it left',
    'Move it right',
    'Nothing'
  ]), 'completed')

  # The options ID will go from 1 to the size of the options passed prefixed by Opt
  match opt.id:
    case 'Opt1':
      E.run([
        'Player: ' + opt.text,
        'Player: Done'
      ])
      # TODO: Move the thing to the left
    case 'Opt2':
      E.run([
        'Player: ' + opt.text,
        'Player: Done'
      ])
      # TODO: Move the thing to the right
    case 'Opt3':
      E.run([
        'Player: Yeah, better to leave like it is.'
      ])
```
![D show_inline_dialog](https://user-images.githubusercontent.com/4536477/168792517-59d5b67e-36ce-4f82-a734-4019f7f0cab6.gif)

# Signals
* **dialog_finished**

  Use this to finish a dialog tree. This will unlock the graphic interface.

* **dialog_options_requested(** options: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) **)**

  Used by **PopochiuDialog.gd** to notify that a list of dialog `options` (of type **PopochiuDialogOption.gd**) may appear on screen. **DialogMenu.gd** connects to this signal in order to render those options.

* **option_selected(** opt: PopochiuDialogOption **)**

  Used by **DialogMenu.gd** to notify an `opt` dialog option in the current list was selected. **PopochiuDialog.gd** connects to this signal in orther to call its [option_selected](./Dialog#methods) method, which will be used in your scripts to react to that selection.

* **inline_dialog_requested(** options: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) **)**

  Used to notify that a list of dialog `options` (of type [String](https://docs.godotengine.org/en/stable/classes/class_string.html)) may appear on screen. **DialogMenu.gd** connects to this signal in order to render those options. You don't need to call this directly. The ***show_inline_dialog*** method does this for you.
