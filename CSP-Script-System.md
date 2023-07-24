The entity-component-based nature of the CSP multiplayer architecture comprises individual components, such as Images, Videos and Buttons, which can be combined together in any combination to create unique pieces of content.

The Connected Spaces Platform's [Script Component](https://github.com/magnopus-opensource/connected-spaces-platform/blob/develop/Library/include/CSP/Multiplayer/Components/ScriptSpaceComponent.h) and [Script System](https://github.com/magnopus-opensource/connected-spaces-platform/blob/develop/Library/include/CSP/Systems/Script/ScriptSystem.h) is what enables content creators to author complex and engaging interactions with this content, via CSP client applications.

The Script Component is the glue that holds these components together. Using the Script Component, creators can define the causal relationships between different components and triggering events.

# EntityScript
The Script Component can be added to all Entities, including Avatars. Like the other components, it has replicated properties accessible from the Clients via getters and setters. The Script Component's associated JavaScript code is stored as a replicated string property.

The JavaScript code is compiled to bytecode and interpreted by [QuickJS Javascript Engine](https://bellard.org/quickjs/), which supports the ES2020 standard and features.

To access the script on a CSP Entity we use the following:

`EntityScript* Script = Entity->GetScript();`

There are several useful things you can do with `EntityScript`, including updating the script, invoking it directly, checking for errors, and getting error messages back. For more information on the API, head over [here](https://builds.magnoboard.com/connected-spaces-platform/api/classcsp_1_1multiplayer_1_1_entity_script.html#class-documentation).

# Actions
Scripts can invoke events, known as actions, to which client applications can respond directly to. At the client level, each component is responsible for defining and managing its own component actions using the `RegisterActionHandler` and `UnregisterActionHandler` functions on [ComponentBase](https://github.com/magnopus-opensource/connected-spaces-platform/blob/develop/Library/include/CSP/Multiplayer/ComponentBase.h).

So if a script invoked an action like this...
```
processButtonClick()
{
    invokeAction('PlayVideo')
}
```
Then an Unreal client could respond to it at the client level like this...

```c++
void MyUnrealCSPComponent::RegisterActionHandler(...)
{
    ...
    // Initialise the action handler for a 'play video' action
    const csp::multiplayer::ComponentBase::EntityActionHandler PlayVideoHandler =

        [](csp::multiplayer::ComponentBase& Component,         
        csp::common::String ActionId, csp::common::String ActionParams)
        {
            // my response to the action being fired from script
        };

    // Register the action handler
    BoundCSPSpaceComponent->RegisterActionHandler("PlayVideo", PlayVideoHandler);
}

void MyUnrealCSPComponent::UnregisterActionHandler()
{
    ...
    // Unregister the action handler for the play video action
    BoundCSPSpaceComponent->UnregisterActionHandler("PlayVideo");
}
```

# Messages
Script messages are synonymous with events within the CSP scripting runtime environment. Any object with access to the Script Component of a specific SpaceEntity can post messages to it. The Script Component can then define how it responds to that message.

## Sending Messages between Entity Scripts
Using the script system, entities can send messages to other entities running scripts. Scripts can post messages to one another using the ‘PostMessage’ function.

So when one entity posts a `HeyThere` message...

```
PostAMessage()
{
    var spaceEntity = TheEntitySystem.getEntityByName("OLY-SPACEENTITY-2115");
    spaceEntity.postMessage("HeyThere", "MyParameters");
}

```

The other entity can respond to it.

```
SomebodySaidHey(Params)
{
    // respond to the message
}

ThisEntity.subscribeToMessage("HeyThere", "SomebodySaidHey");
```

# Referencing other scripts as Modules
Scripts can import and reference other scripts as Modules using the import keyword with the name of the entity to import the script from.

`import {MyTriggers} from "CSP-SCRIPTENTITY-TRIGGERS-MODULE"`