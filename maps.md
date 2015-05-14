# Requirements

The map(s) must keep track of:

1. natural resources
2. non-destructible elements (such as craters)
3. user-built walls/floors
4. user-build objects (such as tool bench, doorways)
5. walk-able vs non-walk-able areas, including semi-walk-able, such as slow goop vs flat ground.  (must be minimal and fast for pathing)
6. Seedable

# Format

### Collision Map
This map is for requirement 5. It is a 1d array of integers from 0 to 9999. It will keep track of areas that are highly walkable (0) to areas that are collision (9999). Areas in-between will impede the speed of the entity.

Note that this array should be [Uint8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) for better performance.

```js
var map = new Uint8Array();
var width = 128;
var height = 128;

// populate map with random integers 0...9999
for (var i = 0; i < width * height; i++) {
  map[i] = Math.floor(Math.random() * 10000);
}

// retrieve coordinates x=64, y=57
var tile = map[x + y * width];

```
# Saving/Loading

# Graphics

# Map Changes
 