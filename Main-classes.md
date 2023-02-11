These are the main classes Popochiu uses to define the Objects used during the game for players to interact with it.

- [PopochiuClickable](./PopochiuClickable) - Base class of the objects which players interact with inside rooms: Props, Hotspots and characters.
- [PopochiuRoom](./PopochiuRoom) - Rooms are the scenes in Popochiu.
  - [PopochiuWalkableArea](./PopochiuWalkableArea) - The areas where characters can move.
  - [PopochiuProp](./PopochiuProp-Interface) - Visual elements in the Room that can have interaction.
  - [PopochiuHotspot](./PopochiuHotspot-pointer) - Areas players can interact with.
  - [PopochiuRegion](./PopochiuRegion-pointer) - Can trigger events when the player walks on them.
- [PopochiuCharacter](./PopochiuCharacter) - Any Object that can move, walk, navigate rooms, have an inventory, etc.
- [PopochiuInventoryItem](./PopochiuInventoryItem) - An object the player can grab and use in Props, Hotspots, characters and other inventory items.
- [PopochiuDialog](./PopochiuDialog) - Branching dialogs that show options for players to select and trigger actions.
- [AudioCue](./AudioCue) - Audio clips (music or sounds) that can be played, faded, or stopped.
  - [AudioCueSound](./AudioCueSound)
  - [AudioCueMusic](./AudioCueMusic)