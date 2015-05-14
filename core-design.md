## rendering 
* pixie.js

## map data
* @ddmills ?
* 2d int array layers?
* pathfinding, the lib/algo from previous game was very good

## Component Entity System
* @selfsame
* mars base taught us that OOP is very bad for games
* C/E will be designed for both .cljs and .js
  * this is how we will work together :)
  * Components will be serializable
    * entities can be loaded or saved as json/edn
    * or made programatically

## Graphics
* propose we make blender add-on to render models into appropriate formats
  * auto packs sprite sheets
  * generates json for the sprites and animations
  * [texturepacker](https://www.codeandweb.com/texturepacker) works really well with pixi
  * We can change resolution or lighting and re-generate all sprites
* format for 9-patch assets like walls

## UI
* html overlay or render with pixie?
* can we use react from both js and cljs in same system?

## value types
* vector2
* int-vector2 for tile coords?
* grid-shape (for multi-tile game objects) ?