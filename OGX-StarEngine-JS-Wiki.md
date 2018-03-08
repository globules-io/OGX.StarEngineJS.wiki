> OGX StarEngine JS is a multilevel, camera based, fast scrolling isometric gaming engine. 
> The demo files in this quick start up guide are located [here](https://github.com/globules-io/OGX.StarEngineJS.demo)

## Origin
> It was first created in AS3.0 to make Adobe AIR games. Due to the loss of popularity of Actionscript, this project has been abandoned. This is a mini port to Javascript as some features such as the physic engine will be left out for now.

## Depedencies
> OGX StarEngine JS requires [jQuery](https://github.com/jquery/jquery) (temporary) and [PixiJS V4](https://github.com/pixijs/pixi.js). A physic engine might be added at some point.

## Maps
> OGX StarEngine uses a proprietary map format and a 2D tool to build maps that is not included in this repo but will be added to another repo and as an online tool.

## Sprites
> OGX StarEngine use sprite sheets via PixiJS

## Syntax

     let config = {
          container:'canvas', 
          tileSize:77, 
          zoom:1, 
          levels:3, 
          level:0, 
          layer:'tiles', 
          width:840, 
          height:420,
          textures:['img/sprites_json/level0', 'img/sprites_json/level1', 'img/sprites_json/level2']
     };	
     let engine = new  OGX.StarEngine.PixiTileEngine(config);
     let mapConverter = new  OGX.StarEngine.MapConverter();
     let camera = new  OGX.StarEngine.Camera({name:'cam', x:1540+39, y:3080+39, viz:{x:14, y:14}});	
     //....
     engine.setCamera(camera);
     engine.setMap(map);

## HTML

     <body>    
    	<div id="canvas" style="width:840px; height:420px; border:solid 1px #CCC;"></div>
     </body>



