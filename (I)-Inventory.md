# Description

Use it to handle the inventory. Is the shortcut for **IInventory.gd**, and can be used (from any script) with **I** (E.g. `I.add_item('Card')`).

Some things you can do with it:

* Add and remove items in the inventory.
* Make the cursor take the appeareance of an inventory item.
* Know when an item has been added or removed.

Examples
```
I.add_item_as_active('Key') # Adds the "Key" item to the inventory and makes it the current selected item (this changes the cursor)
I.remove_item('Card')
I.connect('item_add_done', self, '_say_something') # Call the "_say_something" method once an item is added to the inventory
```

# Properties
TODO

# Methods
TODO

# Signals
TODO