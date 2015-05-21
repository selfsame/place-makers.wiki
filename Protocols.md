Protocols are used internally.  Components can provide protocol functions which will be called for different stages of it's lifecycle




### deserialize(c, data)
configure the newly constructed component from a data object.  By default copies all data props onto the component instance. The C.new.foo() ctors have an optional data arg.
* TODO

### init(c)
```init``` is called after Component instance has been constructed and deserialized. The component has not been attached to an entity yet, **there is no c.owner!**

### mount(c)
"Mounting" is the concept of E/C trees that are active.  An example would be multiple "scenes" that are mounted and unmounted.

The ```mount``` protocol is recursively called for components after they are added into a mounted tree.  A root node will need to be mounted with ```E.mount(root)```

An example of mount: The sprite component needs to find a pixi comp to attach to:

```js
mount:
   function(c){
     pixi = c.owner.findAncestorComponents("pixi");
     pixi.stage.addChild(c.instance);
   }
```

### update(c)
state updates


### unmount(c)
called right before removing from a mounted tree. Typically used to clean up any outside references to this component.

### destroy(c)
called right before component is purged from the ce.core databases.


### serialize(c)
Return an Object that can be converted to JSON. Defaults to returning the component instance.
* TODO


### HTML(c)
used for window.inspect()