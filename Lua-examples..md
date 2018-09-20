## Create game object (Client)

```lua
World.load_model("./assets/models/scene/scene.obj", "scene_01")
ent = World.create_game_object()
ent:with_model("scene_01")
ent:with_position(0, 0, 0)
ent = ent:build()
print(ent:name())
```

## Move game object (0.3.0)
```lua
World.load_model("./assets/models/cube/cube.obj", "cube") -- Can be called only from client, if you want to move cube
--from server move this line to client side

ent = World.create_game_object()
ent:with_model("cube")
ent:with_position(0, 0, 0)
ent = ent:build()
x = 0

while true do
  x = x + 0.0000001
  ent:set_position(x, 0, 0)
end
```

## Move game object (0.4.0)
```lua
ent = World.create_game_object()
ent:with_model("cube")
ent:with_position(0, 0, 0)
ent = ent:build()
x = 0

AddEvent("Update", "move_object", function()
  x = x + 0.000001
  ent:set_position(x, 0, 0)
end)

AddEvent("OnClientConnected", "preload_models", function(id)
  script = "World.load_model('./assets/models/cube/cube.obj', 'cube')"
  send_lua(script, id)
end)
```