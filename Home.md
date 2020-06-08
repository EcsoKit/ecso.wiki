`ecso` is a powerful Entity-Component-System framework designed for high-level code analyses and aims for a clean and easy to learn API. It is currently highly experimental, and small to no effort as been made towards performances yet. To know more about the ECS architecture, you can visit [the wikipedia page](https://en.wikipedia.org/wiki/Entity_component_system).

The main motivation behind `ecso` is to provide a core ECS library that harmonizes intrinsically with Haxe semantics. The terms used in `ecso` are as follow:
- [entities](Entities): are the objects of the game/application.
- [components](Components): are capacities an entity has (such as position, shape, id, gravity...).
- [systems](Systems): are functions that have access to components (see `foreachEntity`).
- [archetypes](Archetypes): are compound types that represent components (such as `{ componentA : Int, componentB : Int }`).

Use the menu on the side to navigate through the documentation.