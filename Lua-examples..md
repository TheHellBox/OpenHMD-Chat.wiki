## Create game object (Client)

```lua
World.LoadModel("./assets/models/scene/scene.obj", "scene_01")
ent = World.CreateGameObject()
ent:with_model("scene_01")
ent:with_position(0, 0, 0)
ent = ent:build()
print(ent:name())
```

## Move game object (0.4.0)
```lua
ent = World.CreateGameObject()
ent:with_model("cube")
ent:with_position(0, 0, 0)
ent = ent:build()
x = 0

AddEvent("Update", "move_object", function()
  x = x + 0.000001
  ent:set_position(x, 0, 0)
end)

AddEvent("OnClientConnected", "preload_models", function(id)
  script = "World.LoadModel('./assets/models/cube/cube.obj', 'cube')"
  Network.SendLua(script, id)
end)
```