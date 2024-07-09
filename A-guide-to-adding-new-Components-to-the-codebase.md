# Creating New Components
A common practice when developing in CSP is adding new Component classes to the library. This page details this process so that all the relevant steps are tackled and the new feature contains all the functionality expected of a new component.

## Add the new Component class
The first thing to do will be adding the new class files. The header files are to be added to `Library/include/CSP/Multiplayer/Components/`, while CPP files should go in `Library/src/Multiplayer/Components/`.

Add your component code, using the other components as examples.

## Add a ComponentType entry 
In `Library/include/CSP/Multiplayer/ComponentBase.h`, add an enum entry to the `ComponentType` enum, with your component name, ensuring it is added to the end of the enum, and not inserted!

## Add a component instantiation case
In `Library/src/Multiplayer/SpaceEntity.cpp`, in `InstantiateComponent`, add a case for your component type, so that it can be instantiated correctly.

## Script Binding
This part is more involved, but very important to be done correctly.
First create a script interface header and cpp file both in this folder: `Library/src/Multiplayer/Script/ComponentBinding/`
The header file should contain declarations of script properties, using the macro you see in other interface files. The CPP follows a similar process. Use the existing script interfaces as an example.
Secondly, within `Library/src/Multiplayer/Script/EntityScriptBinding.cpp`, in the `Bind` and `BindComponents` functions, ensure that handling of your new component is added. This gives scripts access to properties and functions of the component.

## Component Testing
New components need a new unit test file, in the following folder `Tests/src/PublicAPITests/ComponentTests/`, use the existing files as examples for contents. Typically components are only expected to test that their fields set and get correctly, though any additional functionality should be tested also, especially if there are systems that tie in to the component itself.