![icon_character-x4](https://user-images.githubusercontent.com/4536477/168418958-d58826ca-5334-4734-82e6-a816720ae64f.png)
# Description
Each character you create will have its own script file (based on **CharacterTemplate.gd**). This is created with the name you give the character in the **Create character** popup prefixed by Character: E.g. CharacterGlottis.gd, CharacterTrapusin.gd, CharacterManny.gd.

# Methods
* **on_interact()** _void_

Called when _"popochiu-interact"_ (set to Left Mouse Button in the project's Input Map) is used on the character. _E.g. You can use it to make the character react to players interaction_.
> By default this calls to `.on_interact()`. In case you don't overwrite this, it will use the default **PopochiuClickable.gd** ***on_interact()*** call, which shows a game message.
```GDScript
func on_interact() -> void:
  yield(E.run([
    C.walk_to_clicked(), # The PC walks to the clicked character
    'Player: Hi.',
    'Glottis: Hi Manny.', # The clicked character responds
    'Glottis: What do you want now?.'
  ]), 'completed')
  D.show_dialog('ChatWithGlottis') # A branching dialog starts
```

* **on_look()** _void_

Called when _"popochiu-look"_ (set to Right Mouse Button in the project's Input Map) is used on the character. _E.g. You can use it to make the character react to players looking interaction_.
> By default this calls to `.on_look()`. In case you don't overwrite this, it will use the default **PopochiuClickable.gd** ***on_look()*** call, which shows a game message.
```GDScript
func on_look() -> void:
  E.run([
    C.face_clicked(),
    'Player: It is really small.',
    "Player: I can't believe Glottis fits in there."
  ])
```

* **on_item_used(**`item: PopochiuInventoryItem`**)** _void_

Called when an inventory item is used on the character. Use the ***script_name*** property of `item` to see which was used.
> By default this calls to `.on_item_used(item)`. In case you don't overwrite this, it will use the default **PopochiuClickable.gd** ***on_item_used(item: PopochiuInventoryItem)*** call, which shows a game message.
```GDScript
func on_item_used(item: PopochiuInventoryItem) -> void:
  if item.script_name == 'DenturesWithTeethCopy':
    yield(E.run([
      'Eva: Manny, this looks like a perfect impression of your teeth.',
      'Eva: We can use this as a mold to make a fake set of teeth...',
      'Player: Good work soldier'
    ]), 'completed')
    E.goto_room('ToPetrifiedForestCinematic')
```