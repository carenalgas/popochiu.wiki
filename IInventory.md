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
* **add_item(**`item_name: String, is_in_queue: bool = true, animate: bool = true`**)** _void_

  Adds the **PopochiuInventoryItem** with ***script_name*** equals to `item_name` to the inventory. If you want to use it outside a **run**, send `is_in_queue` as `false`. If you don't want the inventory to animate when the item is added, pass `animate` as `false`. If success, it will return the **PopochiuInventoryItem** of the item added, otherwise it will return `Null` (might be that the item was not found or that the inventory is already full). Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

```GDScript
var ii: PopochiuInventoryItem = yield(I.add_item('Key', false, false), 'completed')
if ii:
  prints(ii.in_inventory) # Prints true
else:
  prints('Something went wrong')
```

* **add_item_as_active(**`item_name: String, is_in_queue: bool = true, animate: bool = true`**)** _void_

  Adds the **PopochiuInventoryItem** with ***script_name*** equals to `item_name` to the inventory and makes it the current selected item (the cursor will look like the item's texture). If you want to use it outside a **run**, send `is_in_queue` as `false`. If you don't want the inventory to animate when the item is added, pass `animate` as `false`. If success, it will return the **PopochiuInventoryItem** of the item added, otherwise it will return `Null` (might be that the item was not found or that the inventory is already full). Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

```GDScript
func on_interact() -> void:
  # The Inventory will animate because the 3rd parameter is true by default
  var ii: PopochiuInventoryItem = yield(I.add_item_as_active('Key', false), 'completed')
```
![add_item_as_active](https://user-images.githubusercontent.com/4536477/169498677-a550a1e7-824e-4a6a-8452-45c4d210ed89.gif)

* **is_full()** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_

  Returns `true` if the inventory is full. This depends of the property `E.inventory_limit`.

* **is_item_in_inventory(**`item_name: String`**)** _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_

  Returns `true` if the **PopochiuInventoryItem** with ***script_name*** equals to `item_name` is in the inventory.

* **remove_item(**`item_name: String, is_in_queue: bool = true`**)** _void_

  Removes the **PopochiuInventoryItem** with ***script_name*** equals to `item_name` from the inventory (its instance will be kept in the ***_item_instances*** array). If you want to use it outside a **run**, send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).

* **set_active_item(**`item: PopochiuInventoryItem = null`**)**

  Makes the cursor use the texture of `item`. Call this method without parameters tomake the cursor takes its default appeareance.

* **show_inventory(**`time: float = 1.0, is_in_queue: bool = true`**)** _void_

  Makes the inventory to show for `time` seconds and then hide. If you want to use it outside a [E.run()](./(E)-Engine#methods), send `is_in_queue` as `false`. Can be [yield](https://docs.godotengine.org/en/stable/classes/class_%40gdscript.html#class-gdscript-method-yield).
  > Useful to show where the inventory is during a tutorial.

```GDScript
func on_interact() -> void:
  # Make the inventory to show for 3 seconds
  I.show_inventory(3.0, false)
```
![I show_inventory](https://user-images.githubusercontent.com/4536477/169513905-4c1d4a26-6c15-40d2-aa7f-448760ef05e1.gif)


# Signals
* **inventory_show_requested(** time: float **)**

  Emitted when ***show_inventory()*** is called. **Inventory.gd** connects to this signal in order to show and hide itself.

* **inventory_shown**

  The signal that is emitted when the show and hide animation that shows the inventory has finished. **Inventory.gd** emitts this signal in its ***_show_and_hide()*** method.

* **item_added(** item: PopochiuInventoryItem, animate: _[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)_ **)**

  Emitted by this class in the **add_item** method to notify the Graphic Interface that an item was added to the inventory. This is what makes the item to appear in the inventory (**Inventory.tscn**).

* **item_add_done(** item: PopochiuInventoryItem **)**

  You can connect to this signal to know when a **PopochiuInventoryItem** was successfully added to the inventory. This signal is emitted by **Inventory.gd**.

* **item_removed(** item: PopochiuInventoryItem **)**

  Emitted by this class in the **remove_item** method to notify the Graphic Interface that an item was removed from the inventory. This is what makes the item to disappear in the inventory (**Inventory.tscn**).

* **item_remove_done(** item: PopochiuInventoryItem **)**

  You can connect to this signal to know when a **PopochiuInventoryItem** was successfully removed from the inventory. This signal is emitted by **Inventory.gd**.
