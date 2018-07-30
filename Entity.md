# Entity
Entities are collections of Components.

### API
`entity = Entity()` Creates a new Entity.

`entity = Entity.new()` Alternative constructor.

`entity:give(Component, v1, v2, ...)` Gives the Entity a new Component.

`entity:remove(Component)` Removes a Component from the Entity.

`entity:apply()` Applies the changes from :give'ing and :remove'ing.

`entity:destroy()` Destroys the Entity.

`component = entity:get(Component)` Gets the component from the Entity.

`component = entity[Component]` Works as well.

`hasComponent = entity:has(Component)` Returns true if the Entity has the Component.

### Examples

```lua
-- Creating a new Entity
local Entity = require("concord.entity")
local myEntity = Entity()

-- Creating some dummy Components for demonstrational purposes
local FooComponent = Component(function(e, foo) e.foo = foo end)
local BarComponent = Component(function(e, bar) e.bar = bar end)

-- Attaching and removing a Component from an Entity
-- Call :apply when finalizing your changes
myEntity:give(FooComponent, "foo")
:give(BarComponent, "bar")
:remove(FooComponent)
:apply()

-- Has and Get examples
print(myEntity:has(FooComponent)) -- false
print(myEntity:has(BarComponent)) -- true

local barComponent = myEntity:get(BarComponent)

-- Destroying the Entity
myEntity:destroy()
```

# Notes

**Entity:apply()** Will trigger Concord to check the Entity against all pools again. Use it after finalizing all your changes.

Additionally, component removal done with :remove will only be applied after :apply is called.

**Chaining:** :give, :remove, :apply and :destroy return the entity, and thus can be chained.

