# Requirements

The map(s) must keep track of:

1. natural resources
2. non-destructible elements (such as craters)
3. user-built walls/floors
4. user-built objects (such as tool bench, doorways)
5. walk-able vs non-walk-able areas, including semi-walk-able, such as slow goop vs flat ground.  (must be minimal and fast for pathing)
6. Seedable

# Format

### Collision Map
This map is for requirement 5. It is a 1d array of integers from 0 to 9999. It will keep track of areas that are highly walkable (0) to areas that are collision (9999). Areas in-between will impede the speed of the entity.

Note that this array should be [Uint8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) for better performance.

*Sample Code*
```js
var Map = function(x, y) {
  this._tiles = new Uint8Array();
  this.width = x || 128;
  this.height = y || 128;
}
map.prototype.get = function(x, y) { return this._tiles[x + y * this.width]; }
map.prototype.set = function(x, y, val) { return this._tiles[x + y * this.width] = val; }

// create map
var m = new Map;

// populate map with random integers 0...255
for (var i = 0; i < m.width; i++) {
  for (var j = 0; j < m.height; j++) {
    m.set(i, j, Math.floor(Math.random() * 255));
  }
}

// retrieve a tile at x=64, y=57
var tile = m.get(64, 57);
```

### 
# Saving/Loading



# Graphics

# Map Changes
 