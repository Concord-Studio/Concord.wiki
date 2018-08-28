# System
Systems provide all the logic for your game.

### API
`systemClass = System(filter1, filter2, ...)` Creates a new System Class with an optional amount of filters.
More information about filters down below.

`systemClass = System.new()` Alternative constructor.

`system = systemClass(...)` Creates an instance of the System with optional arguments.

`instance = system:getInstance()` Returns the Instance the System is attached to.

`system:init(...)` Overwriteable function that gets called at System creation.
Arguments from the constructor are propagated to it.

`system:entityAdded(e)` Overwriteable function that gets called when an Entity was added to the System.

`system:entityAddedTo(e, pool)` Overwriteable function that gets called when an Entity was added to a pool of the System.
More information about pools down below.

`system:entityRemoved(e)` Overwriteable function that gets called when an Entity was removed from the System.

`system:entityRemovedFrom(e, pool)` Overwriteable function that gets called when an Entity was removed from a pool of the System.
More information about pools down below.

`system:enabledCallback(callbackName)` Overwriteable function that gets called when a System's callback is enabled.

`system:disabledCallback(callbackName)` Overwriteable function that gets called when a System's callback is disabled.

### Examples

```lua
-- Creating dummy components and a dummy Entity for demonstrational purposes
local FooComponent = Component(function(e, foo) e.foo = foo end)
local BarComponent = Component(function(e, bar) e.bar = bar end)
local DummyEntity  = Entity():give(FooComponent, "foo"):give(BarComponent, "bar")

-- Creating a new System Class
local System = require("concord.system")
local MySystem = System({FooComponent})

function MySystem:init(message)
   print(message)
end

function MySystem:entityAdded(e)
   print(tostring(e).." was added to the System.")
end

function MySystem:update(dt)
   local e
   for i = 1, self.pool.size do
      e = self.pool:get(i)

      local fooComponent = e:get(fooComponent)
      print(fooComponent.foo)
   end

   -- Alternatively:
   -- for _, e in ipairs(self.pool.objects) do
end

-- Creating a new System
local mySystem = MySystem("Hello World!")

-- Creating a System Class with multiple pools
local MultipleSystem = System({FooComponent}, {BarComponent, "barPool"}, {FooComponent, BarComponent, "bothPool"}) -- An unamed filter's name will default to 'pool'

function MultipleSystem:update(dt)
   local e

   for i = 1, self.pool.size do
   end

   for i = 1, self.barPool.size do
   end

   for i = 1, self.bothPool.size do
   end
end
```

# Filters and Pools
System's will only work on the Entities in their pools.
Which Entities a pool will contain is defined by it's filter.

A system can have multiple pools.
These pools are defined with a filter: a table with all the components that are required.
Optionally a string can be added as a name for the pool.
Unnamed pools will default their name to 'pool'.

