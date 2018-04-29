# Instance

Instances are your 'worlds' in Concord. They contain your systems and they contain your entities.
They can be built upon to even act as scenes.

### API
`instance = Instance()` Creates a new Instance.

`instance = Instance.new()` Alternative constructor.

`instance:addEntity(entity)` Add an Entity to the Instance.

`instance:removeEntity(entity)` Marks an Entity as removed in the Instance.

`instance:addSystem(system, eventName, callback, enabled)` Add an System to the Instance by the event name.
Can optionally specify the callback function, will default to 'eventName'.

`instance:enableSystem(system, eventName, callback)` Enables a System in the Instance by the event name.
Can optionally specify the callback function, will default to 'eventName'.

`instance:disableSystem(system, eventName, callback)` Disables a System in the Instance by the event name.
Can optionally specify the callback function, will default to 'eventName'.

`instance:setSystem(system, eventName, callback, enable)` Sets a System in the Instance by the event name to the desired state.
Can optionally specify the callback function, will default to 'eventName'.

`instance:emit(eventName, ...)` Emits an event and propagates the arguments.

`instance:clear()` Removes all Entities from the Instance.

### Examples

```lua
local Instance = require("concord.instance")
local myInstance = Instance()

-- Creating a dummy Entity and System for demonstrational purposes
local myEntity = Entity()

local MySystem = System({})
function MySystem:update(dt)
   print("Update")
end

function MySystem:custom()
   print("Custom")
end

local mySystem = MySystem()

-- Adding an Entity to the Instance
myInstance:addEntity(myEntity)

-- Removing an Entity from the Instance
myInstance:removeEntity(myEntity)

-- Adding a System to the Instance
myInstance:addSystem(mySystem, "update")
myInstance:addSystem(mySystem, "draw", "custom", false) -- The method 'custom' hooks into draw, and is disabled by default

-- Enabling and disabling a System
myInstance:enableSystem(mySystem, "draw", "custom")
myInstance:disableSystem(mySystem, "draw", "custom")
myInstance:setSystem(mySystem, "draw", "custom", true)

-- Emitting an Event
myInstance:emit("update", love.timer.getDelta())
myInstance:emit("draw")

-- Remove all Entities
myInstance:clear()
```
