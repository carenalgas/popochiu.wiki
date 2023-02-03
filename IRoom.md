> **IMPORTANT:** In future versions of Popochiu (> 1.9.0) this class will become more relevant in terms of room management. That will imply that new properties and methods will appear.

# Description

Use it to access props, hotspots, regions and walkable areas in the current room; or to access to data from other rooms. Is the shortcut for **IRoom.gd**, and can be used (from any script) with **R** (E.g. `R.get_prop('Drawer')`).

Examples
```
R.get_prop('Scissors').modulate.a = 1.0 # Get Scissors prop and make it visible
R.Outside.state.is_rainning # Access the is_rainning property in the Outside room
```



# Properties

## Public

* **current** [PopochiuRoom](./PopochiuRoom). *Default* `null`. A reference to the current room (same as `E.current_room`).

## Private

* **_room_instances** [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html). *Default* `{}`. Holds temporary instances of rooms accessed from the current room with `R.AnotherRoom.some_property`.
  
  > This [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) is cleared each time players leave a room.



# Methods

## Public

* **clear_instances()** *void*

  Clears the `_room_instances` to free memory and orphan childs.

* **get_hotspot(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `hotspot_name` **)** *[PopochiuHotspot](./PopochiuHotspot)*

  Returns the [PopochiuHotspot](./PopochiuHotspot) inside the *"hotspots"* group which `script_name` matches `hotspot_name`.

* **get_hotspots()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuHotspots](./PopochiuHotspot) inside the *"hotspots"* group.

* **get_point(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `point_name` **)** *[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)*

  Returns the global position of the [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) node inside `$Points` which `name` is equal to `point_name`. Returns `Vector2D.ZERO` if the node doesn't exists.

* **get_points()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [Position2D](https://docs.godotengine.org/en/stable/classes/class_position2d.html) inside the `$Points` child.

* **get_prop(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `prop_name` **)** *[PopochiuProp](./PopochiuProp)*

  Returns the [PopochiuProp](./PopochiuProp) inside the *"props"* group which `script_name` matches `prop_name`.

* **get_props()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuProps](./PopochiuProp) inside the *"props"* group.

* **get_region(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `region_name` **)** *[PopochiuRegion](./PopochiuRegion)*

  Returns the [PopochiuRegion](./PopochiuRegion) inside the *"regions"* group which `script_name` matches `region_name`.

* **get_regions()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuRegions](./PopochiuRegion) inside the *"regions"* group.

* **get_runtime_room(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `script_name` **)** *[PopochiuRoom](./PopochiuRoom)*

  Returns the instance of the room accessed with **R**. It stores the instance in `_room_instances` for quicker later access.

* **get_walkable_area(** [String](https://docs.godotengine.org/en/stable/classes/class_string.html) `walkable_area_name` **)** *[PopochiuWalkableArea](./PopochiuWalkableArea)*

  Returns the [PopochiuWalkableArea](./PopochiuWalkableArea) inside the *"walkable_areas"* group which `script_name` matches `walkable_area_name`.

* **get_walkable_areas()** *[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)*

  Returns all the [PopochiuWalkableAreas](./PopochiuWalkableArea) inside the *"walkable_areas"* group.
