![icon_inventory_item-x4](https://user-images.githubusercontent.com/4536477/168418969-0231ef4c-864d-4ba0-846c-c9ca3be2b86d.png)
# Description
Each inventory item you create will have its own script file (based on **InventoryItemTemplate.gd**). This is created with the name you give the item in the **Create inventory item** popup prefixed by Inventory: E.g. InventoryMasterKey.gd, InventoryScythe.gd, InventoryCardDeck.gd.

# Methods
* **on_interact()** _void_

Called when _"popochiu-interact"_ (set to Left Mouse Button in the project's Input Map) is used on the item. _E.g. You can use it to make the item as the active item_.
> By default this calls to `.on_interact()`. In case you don't overwrite this, it will use the default **PopochiuInventoryItem.gd** ***on_interact()*** call, which shows a game message.
```GDScript
func on_interact() -> void:
  I.set_active_item(self) # Makes the cursor look like the item and be the PopochiuInventoryItem passed to on_item_used() methods
```

* **on_look()** _void_

Called when _"popochiu-look"_ (set to Right Mouse Button in the project's Input Map) is used on the item. _E.g. You can use it to make the PC say something about the item_.
> By default this calls to `.on_look()`. In case you don't overwrite this, it will use the default **PopochiuInventoryItem.gd** ***on_look()*** call, which shows a game message.
```GDScript
func on_look() -> void:
  E.run([
    'Player: It is a master key.',
    'Player: I can go anywhere with this!'
  ])
```

* **on_item_used(**`item: PopochiuInventoryItem`**)** _void_

Called when an inventory item is used on the item. Use the ***script_name*** property of `item` to see which was used.
> By default this calls to `.on_item_used(item)`. In case you don't overwrite this, it will use the default **PopochiuInventoryItem.gd** ***on_item_used(item: PopochiuInventoryItem)*** call, which shows a game message.
```GDScript
func on_item_used(item: PopochiuInventoryItem) -> void:
  if item.script_name == 'Bullet':
    yield(E.run([
      'Player: Great.',
      I.remove_item('Gun'),
      I.remove_item('Bullet'),
      I.add_item_as_active('LoadedGun'),
      'Player: Say hello to my little friend!'
    ]), 'completed')
```

* **added_to_inventory()** _void_

Called after the item is added to the Inventory.
> By default this calls to `.added_to_inventory()`. In case you don't overwrite this, it will use the default **PopochiuInventoryItem.gd** ***added_to_inventory()*** call, which does nothing 🤓 .
```GDScript
func added_to_inventory() -> void:
  if Globals.game_state.get(GameState.BATTERY_FULL):
    description = 'Battery charged'
  else:
    description = 'Battery empty'
```

