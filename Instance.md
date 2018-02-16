#Instance

Instances are your 'worlds' in Fluid. They contain your systems and they contain your entities.
They can be built upon to even act as scenes.

### API
```
instance = Instance()
-- Or
instance = Instance.new()
```
Creates a new Instance.

```
instance:addEntity(entity)
```
Add an Entity to the Instance.

```
instance:removeEntity(entity)
```
Remove an Entity from the Instance.

```
instance:addSystem(system, eventName)
```
Add an System to the Instance by the event name.

```
instance:removeSystem(system)
```
Remove an System from the Instance.
