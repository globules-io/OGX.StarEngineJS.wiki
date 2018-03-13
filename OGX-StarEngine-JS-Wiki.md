> OGX StarEngine JS is a multilevel, camera based, fast scrolling isometric gaming engine that can render insanely huge maps with tons of objects. It also including an interior vs exterior rendering modes, multiple cameras and hot swap and more.
> The demo files in this quick start up guide are located [here](https://github.com/globules-io/OGX.StarEngineJS.demo). If you want to see the engine in action, you can go [here](http://www.ericparlier.com/ref/globules_star_engine) - note that there is a rendering offset left on purpose to showcase the way it handles tiles on many levels.

> OGX StarEngine JS is being rebuilt from the ground up and a lot might change including a full conversion to ES6.

## Origin
> It was first created in AS3.0 to make Adobe AIR games. Due to the loss of popularity of Actionscript, this project has been abandoned. This is a mini port to Javascript as some features such as the physic engine will be left out for now.

> It was able to render more than 8000 zombies walking around a huge map while consuming relatively low resources on a mid-range mobile device. [Video Here](https://www.youtube.com/watch?v=tIwuoY-rAEk)

## Dependencies
> OGX StarEngine JS [PixiJS V4](https://github.com/pixijs/pixi.js). A physic engine might be added at some point.

## Maps
> OGX StarEngine uses a proprietary map format and a 2D tool to build maps that is not included in this repo but will be added to another repo and as an online tool.

## Sprites
> OGX StarEngine uses sprite sheets via PixiJS

## Quick Start Up Guide
> Check out the [index.html](https://github.com/globules-io/OGX.StarEngineJS.demo/blob/master/index.html) in the demo pack repo to run the engine (adjust paths as needed and add jQuery & PixiJS)

## Future
> OGX StarEngine JS is currently being rewritten in ES6. 

> We are exploring multi-resolution tiles/groups of tiles for intense zoom in/out, which will also require to review the map editor to be able to edit the map at multiple resolutions, which brings a ton of challenges. We are also working on catching up with the features the Actionscript version has.



