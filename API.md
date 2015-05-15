### (proposed)

**C** _global_
```
C(keystring, object) 
//define a component

C.types
//map of registered component constructors

C.new(keystring, config-object)
//manually create a component
```

**E** _global_
```
E(object) 
//new Entity by converting the object arg into components

E()
//new empty Entity

E.~protocol(entity-or-component)
//E will include all protocol fns
```

**component instances**
```
c.uid
//protected ref to a unique int
c.e
//protected ref to a component's entity
```

**entity instances**
```
e.uid
//protected ref to a unique int
```