# World
## Functions
* **create_game_object()**

Creates a GameObjectBuilder.

example:
```lua
ent = World.create_game_object()
ent = ent:build()
```

* **get_all_objects()**

Returns a list of game objects.

example:
```lua
objects = World.get_all_objects()
for k, v in ipairs(objects) do
	print(v:name())
end
```

* **get_game_object(name)**

Gets game object with specific name.

example:
```lua
ent = World.get_game_object("player")
ent:set_position(0, 1, 0)
```
* **load_model(path, name)**

Loads model from file

example:
```lua
World.load_model("./assets/models/yourmodel/model.obj", "my_model")
ent = World.create_game_object()
ent:with_model("my_model")
ent = ent:build()
```

# GameObject
## Functions
* **set_position(x, y, z)**

Set position of the game object.

example:
```lua
ent = World.get_game_object("player")
ent:set_position(0, 1, 0)
```
* **name()**

Returns name of game object.

example:
```lua
ent = World.get_game_object("player")
print(ent:name()) -- Will print "player"
```

* **get_position()**

Returns position of the game object

example:
```lua
ent = World.get_game_object("player")
print(ent:get_position())
```

# GameObjectBuilder

## Example
```lua
ent = World.create_game_object()
ent:with_position(0, 1, 0)
ent:with_name("player")
ent:with_model("cube")

ent:build()
```
## Functions

* **with_name(name)**
* **with_position(x, y, z)**
* **with_model(name)**
* **with_rotation(x, y, z, w)**
* **build()**