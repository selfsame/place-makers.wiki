```clj
(def-api FinderAPI [o]
  "find" {:doc "[string *boolean] globally finds entity or undefined (optional boolean true will return Array)"
          :value (fn [s & all]
                   (when-let [named (aget NAME->UID s)]
                     (if (first all)
                       (.map named -o)
                       (-o (aget named 0)))))}
  "findComponents" {:doc "[string] returns Array of found components attached to this entity."
          :value (fn [s] (let [here (.filter (.map (:c @o) -o) #(= (.-type %) s))]
                           (.apply (.-concat here) here
                                   (.map (.map (:e @o) -o) #(.findComponents % s)))))}
  "findAncestorComponents" {:doc "[string] returns Array of found components attached to this entity."
          :value (fn [s] (let [here (.filter (.map (:c @o) -o) #(= (.-type %) s))]
                           (if (.-owner o) 
                               (.concat here (.findAncestorComponents (.-owner o) s))
                               here)))})
```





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