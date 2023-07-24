Writing scripts is fun! Here we go over the basics of the script API that is accessible to a creator of scripted interactivity.

A script component is your gateway to adding interactivity to a space. A script component belongs to an entity, and the script assigned to the script component has it’s own script context. That means state, and variables, cannot be shared across different script components directly.

# The Basics

There are certain globals that are accessible to any script, at any point in the script’s lifetime.

`OKO.Log` allows you to print messages to the developer console (very useful for debugging scripts).

`globalThis.TheEntitySystem` is the interface to the entity system which manages all state for all entities within the space. From here, other entities and avatars can be accessed.

`globalThis.ThisEntity` is the entity that owns the script that is being executed. From here, properties for the entity can be get and set, other components can be accessed, and their state can be mutated too!

## TheEntitySystem

Responsible for retrieving sets of entities, either space objects, or other users.

`getEntities()` gets all Entities within the space.

`getAvatars()` gets all Entities that represent a user.

`getEntityByName()` gets an entity by its name.

`getEntityByID()` gets an entity by its id.

## Entity
An entity defines one particular collection of components in the space, along with some other basic attributes, such as its world transform and who owns it.

`position`, `rotation` and `scale` are the properties defining the world-space transform of the entity. These can be read from and written to in script.

`getComponents()` gets all the components that belong to the entity.

`subscribeToMessage('message','callbackFunctionName')` subscribes the entity to a named message, along with the named script function to call when the message is received. **Note that the message could come from any entity in the space**.

`postMessage('message')` invokes a named message, which will be transmitted to all entities in the space.

### Built-in Entity Messages
There are some kinds of messages provided out of the box for you, and you can write scripts to respond to them via `entity.subscribeToMessage()`.

`entityClick` is invoked when an entity's component has been clicked, the params object contains an id (entity id) and cid (component id).

```js
// toggle between two scales on click
globalThis.onClick = (eventName, params) => {
  ThisEntity.scale = ThisEntity.scale.map(v => v * (v >= 1 ? 0.5 : 2));
}

ThisEntity.subscribeToMessage("entityClick", "onClick");
```

`entityTick` is our update loop, this message is invoked once every frame for every entity in the space. The params object contains the delta time.

```js
var time = 0.0;
var rate = 0.1;
  
globalThis.onTick = (eventName, params) => {
  const deltaTime = JSON.parse(dtString).deltaTimeMS;
  var model = ThisEntity.getAnimatedModelComponents()[0];
  model.position = [0, Math.sin(time) * 0.5 + 1, 0];
    
  time += deltaTime * rate;
}

ThisEntity.subscribeToMessage("entityTick", "onTick");
```