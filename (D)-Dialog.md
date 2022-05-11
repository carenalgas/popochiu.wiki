# Description

Use it to start branching dialogs. Is the shortcut for **IDialog.gd**, and can be used (from any script) with **D** (E.g. `D.show_dialog('ChatWithGlottis')`).

Some things you can do with it:

* Start a branching dialog.
* Know when a dialog has finished, or an option in the current list of options is selected.

Examples
```
D.show_dialog('ConfirmAction')
D.connect('dialog_finished', self, '_leave_room') # Calls the "_leave_room" method once the current branching dialog has finished
```

# Properties
TODO

# Methods
TODO

# Signals
TODO