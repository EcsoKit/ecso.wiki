## Callbacks

Since `alpha.6`, `ecso` supports the following metadata annotations on abstract fields:
- `@:ecso.added`: invokes the annotated method when added to an entity.
- `@:ecso.removed`: invokes the annotated method when removed from an entity.

When considering the following archetype:

```haxe
typedef MyArchetype = {
    name:MyComponent
}
abstract MyComponent(String} from String {
    @:ecso.added function onAdded() {
         trace( this + ' added' );
    }
    @:ecso.removed function onRemoved() {
         trace( this + ' removed' );
    }
}
```

- The method `onAdded` is triggered from a creation or a mutation:

```haxe
entities.createEntity(({
    name: "Foo"
}:MyArchetype));

// or

entities.foreachEntity(function(entity:MyArchetype) {
    entity.name = "Bar";
});
```

- The method `onRemoved` is triggered from a deletion or a mutation:

```haxe
entities.foreachEntity(function(entity:MyArchetype) {
    entities.deleteEntity(e);
});

// or

entities.foreachEntity(function(entity:MyArchetype) {
    entity.name = null;
});
```