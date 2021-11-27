This guide covers creating and adding your own golf balls to the [golf]() game. Golf balls can be chosen by the player during avatr creation, and can be shared between clients so that they appear in network games.

Custom balls can be created in any 3D software which supports exporting to [gltf](), and in this guide we'll use the free software [Blender](). To create custom balls you'll also need the game engine model importer, which can be built from source in 'editor' directory of this repository, or binaries for Windows can be downloaded in the mod-kit from [the itch.io]() page. The mod-kit also contains a Blender project with a ball model template.

The ball model geometry is very simple, and also needs very little detail. If you're not using Blender then it is important to note that the measurement units should be set to 1 metre, and that the diametre of the ball is 0.042 units - ie 42mm across.

[[/images/guides/ball/01.png|Ball Dimensions]]

Note also that the origin of the ball is at the *bottom* of the geometry, not the centre.