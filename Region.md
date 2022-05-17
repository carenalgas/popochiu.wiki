![icon_region-x4](https://user-images.githubusercontent.com/4536477/168418939-c63eaded-c686-40e1-acb8-fd1868250fef.png)
# Description
Each region you create will have its own script file (based on **RegionTemplate.gd**). This is created with the name you give the region in the **Create region** popup prefixed by Region: E.g. RegionMysteriousCorner.gd, RegionMetalFloor.gd.

# Methods
* **on_character_entered(**`chr: PopochiuCharacter`**)** _void_

Called when a `chr` (character) enters the region. _E.g. You can use it to change the footsepts sound effect_.
> By default this applies a color (white) to the character. The color is defined in the `tint` property of the region (editable in the ***Inspector***).
```GDScript
func on_character_entered(chr: PopochiuCharacter) -> void:
  if C.player == chr:
    # The footsteps_sfx property is not part of the default PopochiuCharacter.
    C.player.footsteps_sfx = 'sfx_fs_metal'
```

* **on_character_exited(**`chr: PopochiuCharacter`**)** _void_

Called when a `chr` (character) leaves the region. _E.g. You can use it to restore the footsepts sound effect to its default value_.
> By default this applies a white color to the character.
```GDScript
func on_character_exited(chr: PopochiuCharacter) -> void:
  if C.player == chr:
    # The footsteps_sfx property is not part of the default PopochiuCharacter.
    C.player.footsteps_sfx = 'sfx_fs_default'
```