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
    
    C("children", [0, 1], {});
    
    C("wander", 2,
      {update: function(c){
          c.e.pos.x += Math.random() * c - 0.5 * c;
          c.e.pos.y += Math.random() * c - 0.5 * c; }});


    makeActor = function(){
        return E(
            C.new.actor(),
            C.new.age(),
            C.new.children(),
            C.new.wander());
    }

    root = E(
        makeActor(),
        makeActor(),
        makeActor());
    

    E.init(root);
    E.update(root);
    E.update(root);

```

## console

```js
root.type
"Entity"
root.API
core.cljs:199 UIDAPI
=======
uid: protected uid int

EntityAPI
=======
type: no doc.
children:  Array of direct child entities.
parent:  Parent entity or undefined.
components:  Array of components.
recur:  [f] applies f to all children and components.
add:  [o] mounts a component or entity.
destroy:  [] destroys this entity and all ancestor components and children.


root.children[0]
ec.core.Ent {data: cljs.core.PersistentArrayMap, cljs$lang$protocol_mask$partition0$: 32768, cljs$lang$protocol_mask$partition1$: 65536, _api_: "UIDAPI↵=======↵uid: protected uid int↵↵EntityAPI↵=…ntity and all ancestor components and children.↵↵", recur: function…}
root.children[0].components
[Object, Array[2], Number]
root.children[0].age
Number {cljs$core$IPrintWithWriter$: true, cljs$core$IPrintWithWriter$_pr_writer$arity$3: function, _api_: "UIDAPI↵=======↵uid: protected uid int↵↵ComponentAP…pe: no doc.↵parent:  Returns the owning entity.↵↵", _comp_: "age", parent: (...)…}
root.children[0].age.API
core.cljs:224 UIDAPI
=======
uid: protected uid int

ComponentAPI
=======
type: no doc.
parent:  Returns the owning entity.

```