
* atlas.json uses paths relative to the file.  "place/ball.png" in .json,  fromImage("assets/place/ball.png"), 


```js
i {position: i, scale: i, pivot: i, rotation: 0, alpha: 1…}
_bounds: i
_cacheAsBitmap: false
_cachedObject: null
_cr: 1
_currentBounds: null
_mask: null
_sr: 0
alpha: 1
cacheAsBitmap: (...)
children: Array[0]
filterArea: null
filters: (...)
height: (...)
mask: (...)
parent: ec.core.Ent
pivot: i
position: i
renderable: true
rotation: 0
scale: i
visible: true
width: (...)
worldAlpha: 1
worldTransform: i
worldVisible: (...)
x: (...)
y: (...)
__proto__: i
```






## typed array test

```clj
(.-length js/flTyped)
; 200000
(time
  (let [c (.-length js/flTyped)]
    (loop [i 0]
        (when (< i c)
          (aset js/flTyped i (rand-int 128))
          (recur (inc i))))))
;"Elapsed time: 158 msecs"
```


```clj
(aset js/window "std" ec.standard)
```

```js
Object {animation_frame: function, append_child: function, pump: function, __GT_pump: function, TAGGED: cljs.core.Atom…}
TAGGED: cljs.core.Atom
__GT_children: function ec$standard$__GT_children(parent,col){
__GT_pump: function ec$standard$__GT_pump(parent,_){
__GT_tag: function ec$standard$__GT_tag(parent,key){
animation_frame: function ec$standard$animation_frame(f){
append_child: function ec$standard$append_child(el,node){
children: function (parent,col){
find: function ec$standard$find(k){
pump: function (parent,_){
tag: function (parent,key){
__proto__: Object
```



```clj
(std/find :game) ;(<E5> <E4> <E3> <E2> <E1>)
```

```js
window.std.find("game")
[Object, Object, Object, Object, Object]
```