Prerequire : php, poo, uml
Minimum config : 7.^
IDE: netbeans

# what is devups
devups is a php framework created by spacekola, to solve it's problem of building base version of complex project, base on the UML analysis, especially class diagram. In sommary it takes a file call datacore who's the representation of a class diagram, to generate a base administration of software.

# devups structure

devups has 2 levels of modularity
- component whos content modules
- module whos content entities

# Data-core

Devups comes with a concept it calls data core.
## what's a data-core
Data-core are JSON file who define the model of an element. Those elements can be entity, module or component. in fact, we have three types of data-core
-	entityCore.json define the entity with relation. They are found in Core folder in module (ex: src/devups/ModuleAdmin/Core/)
-	moduleCore.json: define the module with its entities. They’re found on every module root (ex: src/devups/ModuleAdmin/moduleadminCore.json)
-	componentCore.json: define the component with its modules. Found on component root. (ex: src/devups/devupsCore.json)

## What’s the really purpose of data-core?

There is some time you want to reuse either an entity, a module or even an entire component from a preview project. but the fact is, on that project you made great modification on the code source. In that situation you will copy the code then start to deal with the rebuilding of the original version. And we know that if it’s not some line we forgot to delete or some other we didn’t replace, we will end at a moment with a bug of requirement or other stuff as simples that pits off. with 1 or 3 entities we may deal with but when it comes to several modules hum oh oh :D.
And that’s where coming the utility of the data core. Because it is normalized and easy to modified (note that, else you have not a really big update you want, you won’t often update that file) at any stage of your project you can share your model on any other project without problem of integration.
In conclusion data core conserve the model of either entity, module or component for the developer to rebuild or share a part of his project at any moment without interfere with the progression of his project or even better, rapidly progress with the other without think of integration.

All those promises are fulfilled by this command:
`-	php devups core:g:component component_name`
`-	php devups core:g:module component_name/module_name`
`-	php devups core:g:crud component_name/module_name/entity_name`
