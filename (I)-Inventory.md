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
* **active** _PopochiuInventoryItem_ The inventory item that is currently selected.

# Methods
* **add_item(**`item_name: String, is_in_queue: bool = true, animate: bool = true`**)**

  `⌛ coming soon...`

* **add_item_as_active(**`item_name: String, is_in_queue: bool = true`**)**

  `⌛ coming soon...`

* **is_item_in_inventory(**`item_name: String`**)**

  `⌛ coming soon...`

* **remove_item(**`item_name: String, is_in_queue: bool = true`**)**

  `⌛ coming soon...`

* **set_active_item(**`item: PopochiuInventoryItem = null`**)**

  `⌛ coming soon...`

# Signals
* **item_added(** item: PopochiuInventoryItem, animate: _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **)**

  `⌛ coming soon...`

* **item_add_done(** item: PopochiuInventoryItem **)**

  `⌛ coming soon...`

* **item_removed(** item: PopochiuInventoryItem **)**

  `⌛ coming soon...`

* **item_remove_done(** item: PopochiuInventoryItem **)**

  `⌛ coming soon...`
