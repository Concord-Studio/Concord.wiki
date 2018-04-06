# Component

**Note:**  For efficieny sake Components come in 2 types:
1. Components. These are custom defined constructors for:
2. Data bags. These hold the data and are attached to entities.

In this explanation, "Components" will refer to the constructors, while "Bags" will refer to the data bags created from them.

***


Components are data bags that are attached to an Entity.
Generally, each Entity will have it's own Bag from a Component.

Components may contain functionality to modify their own values as well. Bags can optionally inherit these.

### API
```
component = Component(populate, inherit)
-- Or
component = Component.new(populate, inherit)
```

Creates a new Component.

`bag = component.__initialize(v1, v2, ...)`
Internal function. Creates and populates a Bag.

### Examples
```lua
-- Acquiring the Component module
local Concord   = require("concord")
local Component = Concord.component
-- Or
local Component = require("concord.component")

-- Creating a new Component
local myComponent = Component(function(e, foo)
  e.foo = foo
end)

-- Creating a Component with functionality
local Position = Component(function(e, x, y)
  e.x = x
  e.y = y
end, true) -- We are inheriting the Component's functions now

function Position:translate(dx, dy)
  self.x = self.x + dx
  self.y = self.y + dy
end

-- Creating a dummy Entity to work with, and giving it the 'Position' Component
local myEntity = Entity()
myEntity:give(Position, 0, 0)
local position = myEntity:get(Position)

position:translate(100, 0)
print(position.x, position.y) -- 100, 0

-- Note that you do need to inherit to access the function
Position.translate(position, 0, 50)
print(position.x, position.y) -- 100, 50

-- If no populate function is specified, the Component will be a singleton instead, returning 'true' instead of a Bag.
local isVisible = Component()
myEntity:give(isVisible)
print(myEntity:get(isVisible)) -- true
```