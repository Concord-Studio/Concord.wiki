#Instance

Instances are your 'worlds' in Fluid. They contain your systems and they contain your entities.
They can be built upon to even act as scenes.

### API
`instance = Instance()` Creates a new Instance.

`instance = Instance.new()` Alternative constructor.

`instance:addEntity(entity)` Add an Entity to the Instance.

`instance:removeEntity(entity)` Marks an Entity as removed in the Instance.

`instance:flush()` Removes all marked Entities in the Instance.

`instance:addSystem(system, eventName, callback, enable)` Add an System to the Instance by the event name.
Can optionally specify the callback function, will default to 'eventName'.

`instance:enableSystem(system)` Enables a System in the Instance.

`instance:disableSystem(system)` Disables a System in the Instance.

`instance:setSystem(system, enable)` Sets a System in the Instance to the desired state.

`instance:emit(eventName, ...)` Emits an Event.
