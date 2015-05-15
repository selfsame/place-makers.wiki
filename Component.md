# Component

Components are simply a name and an object. They ideally handle discrete aspects of your game system.  An entity is a group of components.  Comps have a pointer to their entity, and often assume the presence of other components in their local hierarchy.  

_Ex: The Gravity comp updates and alters a Velocity comp, which updates Position, which is accessed by Sprite._

## defining components

component defs are registered with API ```C(str, object)```

```
C("name",  
{first:"john",
 last:"doe",
 fullname:function(c){return c.first + " " + c.last;})})
```
When instanced (by entities or directly), they take another object which is merged on top of the default definition. ```C.types.name({first:"joe"})```

Objects are the basis of js and thus components are very generic units.

### entities are constructed not defined

Entities are generic and will be constructed from data, or at runtime by adding and removing components to new or cloned entities.

```js
E({name: {first:"john" last:"doe"},
   stats: {age: 86, sex:"male"},
   speech: {greet:function(c, o){return "Hello I am " + c.e.name.first + " and " + c.e.stats.male}}})
```


## Protocols

A set of standard protocol methods will be used by the core C/E system.
These methods are called on Entities, which will call the protocols on their Components, thus propagating to the entire user system. 

Currently planned are:

```
init 
update 
destroy 
serialize 
deserialize 
copy 
merge
```

Protocols are mandatory system functions, to be replaced when needed.  

For example, the sprite component has a pixie.Sprite() as part of it's data, it needs to construct the instance in ```init```, convert to json compatible object for ```serialize```, and both ```serialize``` and ```deserialize``` itself for ```copy```

* Protocols are a clojure analog for java interfaces, I think?  
* cljs they show up on prototype, you'll see them as:

```js
{_comp_: "demo", cljs$lang$protocol_mask$partition0$: 8390912, cljs$lang$protocol_mask$partition1$: 0, name: "joe"}

;goog.closure compiled

{dg f: 8390912 m: 0 wa: "demo" name: "joe" x: 78 y: 57 __proto__: dg}

```

Component definitions can include protocol methods, by it's name key and a function ```update:function(c){}```

**They are not in the Instanced comps!**

Calling a protocol is an API function ```C.call("destroy", guy)```, It's rarely needed by components. An API will use protocol to init the root entity and pump the game loop.


# problems

## multiple comps on entity

This is sort of an awkward thing in Unity, you can access comps by enity properties, but can also have multiple versions of a comp type.

## comp values restricted to object map

You can't have Arrays or valuetypes, so simple comps have redundant forms  
```
age:{value:24}``` ```children:{col:[{}{}]}
```
