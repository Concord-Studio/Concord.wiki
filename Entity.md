# Entity

The Entity is the core of your objects.
Components are attached to Entities, and systems run on Entities.

### API
`self = entity:give(Component, v1, v2, ...)`
Gives the Entity a new Component.

`self = entity:remove(Component)`
Removed a Component from the Entity.

`self = entity:check()`
Re-pools the Entity. Call this afer :give'ing or :remove'ing Components.

`self = entity:destroy()`
Removes the Entity from it's Instance.

`component = entity:get(Component)`
Gets the component from the Entity.

`hasComponent = entity:has(Component)`
Returns if the Entity has the Component.

### Examples

```lua
-- Acquiring the Entity module
local Fluid  = require("fluid")
local Entity = Fluid.entity 
-- Or
local Entity = require("fluid.entity")

-- Creating a new Entity
local myEntity = Entity()
-- Or
local myEntity = Entity.new()

-- Attaching a Component to an Entity
myEntity:give(myComponent, value_1, value_2, ...)

-- Removing a Component from an Entity
myEntity:remove(myComponent)

-- Call check when finalizing your changes
myEntity:give(FooComponent, "foo")
myEntity:give(BarComponent, "bar")
myEntity:remove(FooBarComponent)
myEntity:check()

-- Has and Get examples
print(myEntity:has(FooComponent)) -- true
print(myEntity:has(FooBarComponent)) -- false

print(myEntity:get(FooComponent)) --[[ {
  foo = "foo",
} ]]

-- Destroying the Entity
myEntity:destroy()
myEntity = nil
```