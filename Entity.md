# Entity
Entities are collections of Components.

### API
`entity = Entity()` Creates a new Entity.

`entity = Entity.new()` Alternative constructor.

`self = entity:give(Component, v1, v2, ...)` Gives the Entity a new Component.

`self = entity:remove(Component)` Removes a Component from the Entity.

`self = entity:apply()` Applies the changes from :give'ing and :remove'ing.

`component = entity:get(Component)` Gets the component from the Entity.

`hasComponent = entity:has(Component)` Returns true if the Entity has the Component.

### Examples

```lua
-- Creating a new Entity
local Entity = require("fluid.entity")
local myEntity = Entity()

-- Creating some dummy Components for demonstrational purposes
local FooComponent = Component(function(e, foo) e.foo = foo end)
local BarComponent = Component(function(e, bar) e.bar = bar end)

-- Attaching and removing a Component from an Entity
-- Call :apply when finalizing your changes
myEntity:give(FooComponent, "foo")
myEntity:give(BarComponent, "bar")
myEntity:remove(FooComponent)
myEntity:apply()

-- Has and Get examples
print(myEntity:has(FooComponent)) -- false
print(myEntity:has(BarComponent)) -- true

local barComponent = myEntity:get(BarComponent)
```