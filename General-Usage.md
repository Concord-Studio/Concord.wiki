Concord can be setup in 2 ways: With or without events.

Without events:
```lua
local Concord = require("concord").init({
  useEvents = false,
})

-- Create a new Instance to work with
local Instance = require("concord.instance")
local myInstance = Instance()

-- Propagate from the love functions to the instance
function love.update(dt)
  myInstance:emit("update", dt)
end

function love.draw()
  myInstance:emit("draw")
end
```

With events:
```lua
local Concord = require("concord").init({
  useEvents = true,
})

-- Create a new Instance to work with
local Instance = require("concord.instance")
local myInstance = Instance()

-- Add the Instance to concord to make it active
Concord.addInstance(myInstance)

-- We can also remove it again
Concord.removeInstance(myInstance)
```

With the event enabled setup all events will automatically be propagated to all Instances added.
However, love callbacks won't be called anymore, and Concord will also overwrite the love.run function.