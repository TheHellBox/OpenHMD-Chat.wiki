As we don't provide any map editor, you have to write lua scripts to create game objects.

Example:

```lua
scene_go = World.CreateGameObject()
scene_go:with_model("scene_model")
scene_go:with_position(1, 2, 3)
scene_go = scene_go:build()

AddEvent("OnClientConnected", "init_player", function(id)
   player = Player.GetByID(id)
   player:SendLua([===[
   World.LoadModel("./assets/models/your_model/scene_model.obj", "scene_model")
   ]===])
end)
```