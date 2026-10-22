# Terrain and World Changes

## What is walkable

Hazards are avoided without being asked: cactus, fire, magma, campfires, berry
bushes and wither roses.

Walkability comes from real collision geometry, not a block list: a state is
pathfindable unless its collision shape is a full cube. **Crops are walkable** —
wheat, carrots, potatoes and beetroots are open ground, and a berry bush is
priced rather than closed.

> Minestom's own navigator reports the opposite in
> [#3224](https://github.com/Minestom/Minestom/issues/3224) and
> [#2813](https://github.com/Minestom/Minestom/issues/2813), where mobs get
> stuck on crops. `CropTraversalE2ETest` walks ticked mobs through a planted
> field so that cannot regress here.

Abilities are never inferred from terrain. Step height, safe fall distance and
diagonal movement are explicit values.

`TerrainType` holds all 27 Minecraft 26.2 path types and their default costs;
mob profiles override them per family.

## Replanning when the world changes

A route is planned against the world as it was.

```java
navigation.watchBlockChanges(instance);
```

Every route the system owns that a changed block may cross is replanned. Each
controller decides whether the block is near enough to the stretch it has left
to walk, so this is cheap even on a busy server.

If you already have block-change plumbing:

```java
navigation.notifyBlockChanged(instance, point);
```

Only controllers whose entity is in that instance react. Either call is safe
from any thread: an affected controller replans on its own next `tick()`, which
is also where its `RouteReplanEvent` fires.

## Unloaded chunks

A search treats chunks that are not loaded as solid. A route toward them ends
at the edge of loaded terrain as `PARTIAL`, with `routeStop()` reading
`TERRAIN_UNLOADED`, rather than failing. Nothing replans automatically when the
chunks load; call `moveTo` again when they do.

Watch it happen:

```java
navigation.eventNode().addListener(RouteReplanEvent.class, e -> {
    if (e.reason() == RouteReplanEvent.Reason.BLOCK_CHANGE) log(e.getEntity());
});
```

## Block tags

Tag membership comes from Minestom's own block registry, so it is whatever the
linked Minestom version says it is.

```java
BlockTagIndex.contains("climbable", block);
BlockTagIndex.contains(Key.key("minecraft", "fences"), block);
```
