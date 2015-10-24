Welcome!!!

This project is an attempt to modify the Java version of a 3D game engine made by BennyQBD (Youtube: thebennybox). The Java version of his game engine has no physics engine, but does have 3D rendering, input, and a great framework for an engine. The goal of this is to add many features to that wonderful engine.

There has been a lot of work (although, mostly confusion because of not writing that one necessary line) going on with the physics engine aspect of this for a while. Mesh colliders should be added soon also, so meshes will be easier and plane colliders can just be replaced with mesh colliders instead of being really flat box colliders.

Basic scene loading from an XML file that was originally hand-typed has been implemented. A level editor is being planned, but not directly being worked on until the essential parts of the engine (at least Rendering, Physics, Triggered Events, XML Level Loading, and Sound) are finished.

Although there is already 3D rendering in the engine, there needs to be a more modular material system so that it is easier to have multiple shaders. It will be waited until after finishing up the Physics and possibly Sound to add this.

A 3D sound engine will be eventually added. The choice of 3D sound engine is still being planned.

Way later on, scripting (most likely JavaScript) will be added. For a simple, similar concept, a basic Triggered Event system should work (think OnKeyDown MoveGameObject, and so on, simple enough to contain inside the XML level). The Triggered Event system will still stay in the engine even after scripting is added. This is so simple things don't require scripting and can be done quickly, while scripting is still there for more advanced things or scripted events and stories.