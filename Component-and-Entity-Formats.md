```js

// a simple component
C('position', {
  'x': 0,
  'y': 1
})

// an explosive 'mine' component
C('mine', {
  'coords': make('position'),
  'exploded': false
});

E('minefield', {
  'mines': [
    make('mine'),
    make('mine', { 'coords': { 'x': 5, 'y': 20 }),
    make('mine', { 'coords': make('position', { 'x': 5, 'y': 20 }))
  ]
});
```