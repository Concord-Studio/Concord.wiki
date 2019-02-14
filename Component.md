# Component

Components are data bags that are attached to an Entity.
A Component will generally only be attached to a single Entity

Components may contain functionality to modify their own values as well.

### API
```
component = Component(populate)
-- Or
component = Component.new(populate)
```

### Examples
```lua
-- Creating a new Component
local Component = require("concord.component")

-- Creating a Component
local Position = Component(function(e, x, y)
  e.x = x
  e.y = y
end)

-- Giving our Component some functionality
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