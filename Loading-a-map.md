### Prerequisites
You want a these in your j3o file: a node named something memorable, this is where your spawn-point will be; and a model with a rigid-body control for your player to stand on. You also want to be using `PixelApplication`

### Loading the map
This is as easy as a single command, `PixelApplication`'s `loadMap()` is what you use, with two arguments,
* `scene` A String pointing to your j3o file, from assets
* `spawnpoint` The name of your spawn node

So loading a scene is as easy as one line of code: `loadMap("Scenes/scene.j3o", "Spawn");`