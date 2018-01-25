# Entity

The Entity is the core of your objects.
Components are attached to Entities, and systems run on Entities.

### API

Acquiring the Entity module
```lua
local Fluid  = require("fluid")
local Entity = Fluid.entity
-- Or
local Entity = require("fluid.entity")
```

Creating a new Entity
```lua
local myEntity = Entity()
-- Or
local myEntity = Entity.new()
```

Attaching a Component to an Entity
```lua
myEntity:give(myComponent, value_1, value_2, ...)
```

Removing a Component from an Entity
```lua
myEntity:remove(myComponent)
```

Re-pooling an Entity
Call this after finalizing your changes to an Entity
```lua
myEntity:check()

-- Example:
myEntity:give(FooComponent, "foo")
myEntity:give(BarComponent, "bar")
myEntity:remove(FooBarComponent")
myEntity:check()
```