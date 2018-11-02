# World
## Functions
* **CreateGameObject()**

Creates a GameObjectBuilder.

example:
```lua
ent = World.CreateGameObject()
ent = ent:build()
```

* **GetAllObjects()**

Returns a list of game objects.

example:
```lua
objects = World.GetAllObjects()
for k, v in ipairs(objects) do
	print(v:name())
end
```

* **GetGameObject(name)**

Gets game object with specific name.

example:
```lua
ent = World.GetGameObject("player")
ent:set_position(0, 1, 0)
```
* **LoadModel(path, name)**

Loads model from file

example:
```lua
World.LoadModel("./assets/models/yourmodel/model.obj", "my_model")
ent = World.CreateGameObject()
ent:with_model("my_model")
ent = ent:build()
```

# GameObject
## Functions
* **set_position(x, y, z)**

Set position of the game object.

example:
```lua
ent = World.GetGameObject("player")
ent:set_position(0, 1, 0)
```
* **name()**

Returns name of game object.

example:
```lua
ent = World.GetGameObject("player")
print(ent:name()) -- Will print "player"
```

* **get_position()**

Returns position of the game object

example:
```lua
ent = World.GetGameObject("player")
print(ent:get_position())
```

# GameObjectBuilder

## Example
```lua
ent = World.CreateGameObject()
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