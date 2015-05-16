```clj
(deftype Bird [name])


(def bird (Comp "bird" (Bird. "joe") {:init #(prn "I'm a comp!" % "with valueOf() " (.valueOf %))}))
(def age (Comp "age" 33 {:init #(prn "I'm a comp!" % "with valueOf() " (.valueOf %))}))


(def e
(Entity.
  (bird)(age)(bird)))

(aset js/window "e" e)

(map init e)
;"I'm a comp!" #<[object Object]> "with valueOf() " #<[object Object]>
;"I'm a comp!" #<33> "with valueOf() " 33
;"I'm a comp!" #<[object Object]> "with valueOf() " #<[object Object]>
```

```js
window.e 
[game.core.Bird, Number, game.core.Bird]
window.e.age
Number {_comp_: "age", _uid_: 70, cljs$core$ICloneable$: true, cljs$core$ICloneable$_clone$arity$1: function, game$core$IThing$: true…}_comp_: "age"_uid_: 70__proto__: Number[[PrimitiveValue]]: 33
window.e.bird
game.core.Bird {name: "joe", _comp_: "bird", _uid_: 69, cljs$core$ICloneable$: true, cljs$core$ICloneable$_clone$arity$1: function…}
window.e.bird == window.e[2]
false
window.e.bird == window.e[0]
true
window.e.age + window.e.age
66
```