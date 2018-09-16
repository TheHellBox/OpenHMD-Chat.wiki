For now, we don't provide any map loader, so you must write lua scripts to create game objects.
You can do this on client side and on server side, if you want to use custom assets, for now you should call `World.load_model(path, name)` function from client side and then spawn game object by creating game object from server side. Example:
## Server
```lua
ent = World.create_game_object()
ent:with_model("scene_01")
ent:with_position(0, 0, 0)
ent = ent:build()
```
## Client
```lua
World.load_model("./assets/models/scene/scene.obj", "scene_01")
```