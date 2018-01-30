# Entity

The Entity is the core of your objects.
Their main purpose is to be a collection of Components.

Components are attached _to_ Entities.
Systems run _on_ Entities.

### API
`entity = Entity()`
`entity = Entity.new()`
Creates a new Entity.

`self = entity:give(Component, v1, v2, ...)`
Gives the Entity a new Component.

`self = entity:remove(Component)`
Removed a Component from the Entity.

`self = entity:check()`
Re-pools the Entity. Call this afer :give'ing or :remove'ing Components.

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

-- Creating some dummy Components for demonstrational purposes
local MyComponent  = Component()
local FooComponent = Component(function(e, foo)
  e.foo = foo
end)
local BarComponent = Component(function(e, bar)
  e.bar = bar
end)

-- Attaching a Component to an Entity
myEntity:give(myComponent, v1, v2, ...)

-- Removing a Component from an Entity
myEntity:remove(myComponent)

-- Call check when finalizing your changes
myEntity:give(FooComponent, "foo")
myEntity:give(BarComponent, "bar")
myEntity:remove(FooComponent)
myEntity:check()

-- Has and Get examples
print(myEntity:has(FooComponent)) -- false
print(myEntity:has(BarComponent)) -- true

print(myEntity:get(BarComponent)) --[[ {
  bar = "bar",
} ]]
```