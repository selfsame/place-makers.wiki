## init(c)
called after a component instance has been constructed, deserialized, and part of an initialized ce.core tree (either by root init or being added to init'd entity)
* NOTE right now you have to manually init entities with E.init(foo)

## update(c)
handles a game loop cycle

## destroy(c)
any component specific cleanup to run before the actual component is purged from the ce.core database.

## serialize(c)
Return an Object that can be converted to JSON. Defaults to returning the component instance.
* NOTE not handled yet

## deserialize(c, data)
configure the newly constructed component from a data object.  By default copies all data props onto the component instance.
* NOTE not handled yet

## HTML(c)
used for window.inspect()
