> OGX StarEngine JS is a multilevel, camera based, fast scrolling isometric gaming engine. 
> The demo files in this quick start up guide are located [here](https://github.com/globules-io/OGX.StarEngineJS.demo)

## Origin
> It was first created in AS3.0 to make Adobe AIR games. Due to the loss of popularity of Actionscript, this project has been abandoned. This is a mini port to Javascript as some features such as the physic engine will be left out for now.

## Dependencies
> OGX StarEngine JS requires [jQuery](https://github.com/jquery/jquery) (temporary) and [PixiJS V4](https://github.com/pixijs/pixi.js). A physic engine might be added at some point.

## Maps
> OGX StarEngine uses a proprietary map format and a 2D tool to build maps that is not included in this repo but will be added to another repo and as an online tool.

## Sprites
> OGX StarEngine use sprite sheets via PixiJS

## Quick Start Up Guide
     //dir & speed
     let dir = {x:0, y:0}
     let speed = 18;		
     
     //Create config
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

     //Init Engine & Camera
     let engine = new  OGX.StarEngine.PixiTileEngine(config);     
     let camera = new  OGX.StarEngine.Camera({name:'cam', x:1540+39, y:3080+39, viz:{x:14, y:14}});	

     //Init Map Converter
     let mapConverter = new  OGX.StarEngine.MapConverter();
     
     //Load a map
     function loadMap(__file, __cb){
          let d = new Date(); 
	  $('#load').load('maps/'+__file+'?v='+d.getTime(), function(__data){							
		$('#load').empty();	
                 onMapLoaded(__data);	        
	   });
      }

      //Convert map, set map and camera and start
      function onMapLoaded(__data){
          map = mapConverter.convertMap('map', __data);		
          engine.setCamera(camera);	
          engine.setMap(map);					
	  setTimeout(start, 1000);
      }

      //start the engine and catch keys
      function start(){
          engine.renderView();
          engine.start();						
	  let intv = setInterval(move, 10);
	  $(window).on('keydown', function(__e){
	        switch(__e.keyCode){
		     case 40:
		     dir.y = 1;
		     break;
						
		     case 38:
		     dir.y = -1;
		     break;				
						
		     case 37:
		     dir.x = -1;
		     break;
						
		     case 39:
		     dir.x = 1;
		     break;					
		}			
	     });
	     $(window).on('keyup', function(__e){
	          switch(__e.keyCode){
		     case 40:
		     dir.y = 0;
		     break;
						
		     case 38:
		     dir.y = 0;
		     break;
						
		     case 37:
		     dir.x = 0;
		     break;				
						
		     case 39:
		     dir.x = 0;
		     break;					
	          }
	    });				
      }

     //Move the camera around
     function move(){
          let s = speed;
          if(dir.x && dir.y){
	       s /= 2;
          }
          camera.x += s*dir.x;
          camera.y += s*dir.y;
     }

     //Load the map
     loadMap('map.txt');

## HTML

     <body>    
    	<div id="canvas" style="width:840px; height:420px; border:solid 1px #CCC;"></div>
        <div id="load" style="display:none;"></div>
     </body>



