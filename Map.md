# Map

## Requirements
The Map must keep track of:

1. natural resources (seedable)
2. non-destructible elements (such as craters)
3. user-built walls/floors
4. user-built objects (such as tool bench, doorways)
5. walk-able vs non-walk-able areas, including semi-walk-able, such as slow goop vs flat ground. (must be minimal and fast for pathing)

## Layers
The map is divided into layers. Each layer has a different set of responsibility and they're all accessible under the main "Map."

1. Pathing Layer `pathing`
2. Ground Layer `ground`
3. Component Layer `component`
4. Graphic Layer (?) `graphic`

### Pathing Layer
This layer is for requirement 5. It is a 1d array of integers from 0 to 9999. It will keep track of areas that are highly walkable (0) to areas that are collision (9999). Areas in-between will impede the speed of the entity.

Note that this array should be [Uint8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) for better performance.

This layer is a result of the other layers.

*Sample Code*
```js
var PathLayer = function(w, h) {
  this._tiles = new Uint8Array();
  this.width = w || 128;
  this.height = h || 128;
}
PathLayer.prototype.get = function(x, y) {
  return this._tiles[x + y * this.width];
}
PathLayer.prototype.set = function(x, y, val) {
  return this._tiles[x + y * this.width] = val;
}

// create layer
var m = new PathLayer;

// populate layer with random integers 0...255
for (var i = 0; i < m.height; i++) {
  for (var j = 0; j < m.width; j++) {
    m.set(i, j, Math.floor(Math.random() * 255));
  }
}

// retrieve a tile at x=64, y=57
var tile = m.get(64, 57);
```

### Ground Layer
The ground layer keeps track of static seed-able properties, and dynamic arbitrary properties.

Soil is an example of a seed-able static property. For soil we can save percentage of clay, sand, and silt:
![](http://epidote.wvgs.wvnet.edu/enviro/soil.gif)

If we want to get advanced, we could track chemical composition:
![](http://core2.gsfc.nasa.gov/research/purucker/seg_individual/Slide19.JPG)

This layer is a 1d array of JSON objects. One JSON tile in this layer might look like this:
```json
{
  "x": 64,
  "y": 67,
  "static": {
    "soil": {
      "clay": "0.3",
      "sand": "0.6",
      "silt": "0.1"
    },
    "atmosphere": {
      "oxygen": 0.0013,
      "carbonDioxide": 0.959,
      "argon": 0.02,
      "nitrogen": 0.019,
      "other": 0.0007
    },
    "tile": {
      "type": "rocks",
      "class": "rock02",
      "rotation": 0
    }
  },
  "dynamic": {
    "tested": false,
    "explored": false
  }
}
```
Where `static` is seed-able and unchanging, and `dynamic` can change as the game progresses, and can also store any additional arbitrary properties. The ground layer is afforded more complexity since it is not under the same speed-sensitive goals of the pathing layer.

### Component Layer

The component layer must keep track of all components on the map. Note that "components" refers to all *static* components - including non-destructible and user-placed objects. Two components can overlap, so this layer inherently has a z-axis. Addition and subtraction of components will affect the collision layer, as such, components cannot be directly added to the layer array, they must follow a process. However - components should know their own dimensions and blueprints.

```js
var componentLayer = function(w, h) {
  this._tiles = [];
  this.width = w || 128;
  this.height = h || 128;

  // initialize with empty arrays here
}

componentLayer.prototype.get(x, y, z) {
  return z == undefined ? this._tiles[x + y * this.width] : this._tiles[x + y * this.width][z];
}

// retrieve neighboring component tiles
componentLayer.prototype.getNeighbors(x, y) { ... }

// returns true if the component can be added, false otherwise
// z index optional
componentLayer.prototype.checkIfAddable(x, y, z, comp) {
  // compare given component to other components in the layer to see if
  // any collisions occur

  // some objects may require the entire "Z" spectrum

  // some objects might not care about the z spectrum, and can be
  // placed at the highest "z"

  // we may have to look at neighboring tiles
}

// reorder all components by Z index in the layer,
// this is used for adding a new object at a given z-index
componentLayer.prototype.reorder() { ... }

// returns true if component was added, false otherwise
// z index optional
componentLayer.prototype.add(x, y, z, comp) { ... }
```

### Graphic Layer
Should the map components draw themselves, and the map ground tiles will draw themselves as well? Implementation may depend on Pixi.js.

## Common Layer Fields and Functions
```js
width;
height;

get(x, y);
set(x, y);

neighbors(x, y);
getInRect(x, y, w, h);
getRectNeighbors(x, y, w, h);
isOutOfBounds(x, y);
```

## Saving/Loading


 