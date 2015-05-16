## demo

```js

    C("pos", {x:0, y:0}, {});
    
    C("age", 32, {});
    
    C("actor", 
      {name: "joe"},
      {init: function(c){
          console.log("init:" + c.name + ", " + c.e.age + " years old.");
      },
       update: function(c){
           console.log(c.e.pos.x, c.e.pos.y);
       }})
    
    
    C("wander", 2,
      {update: function(c){
          c.e.pos.x += Math.random() * c - 0.5 * c;
          c.e.pos.y += Math.random() * c - 0.5 * c; }});


    makeActor = function(){
        return E(C.new.actor(), 
                 C.new.age(),
                 C.new.pos(), 
                 C.new.wander());
    }


    root = makeActor();

    E.init(root);
    E.update(root);
    E.update(root);

```

## console

```js
[ec.core]
dev.html:19 init:joe, 32 years old.
dev.html:22 0 0
dev.html:22 -0.24551972234621644 0.35859813587740064
root
[5, 6, 7, 8]
root.actor
Object {name: "joe", cljs$core$IPrintWithWriter$: true, cljs$core$IPrintWithWriter$_pr_writer$arity$3: function, _comp_: "actor", _uid_: 5…}
root[0]
5
root.valueOf()
[Object, Number, Object, Number]
root.age
Number {cljs$core$IPrintWithWriter$: true, cljs$core$IPrintWithWriter$_pr_writer$arity$3: function, _comp_: "age", _uid_: 6, e: (...)…}
root.age.e
[5, 6, 7, 8]
E.destroy(root)
null
root
[5, 6, 7, 8]
root.valueOf()
[null, null, null, null]
```