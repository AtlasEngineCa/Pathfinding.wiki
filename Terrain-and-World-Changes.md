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

`TerrainType` holds all 27 Minecraft 26.4 path types and their default costs;
mob profiles override them per family.

## Where this differs from Minecraft

The features are Minecraft's. The behaviour is not a copy of it: where the
game's own pathfinding leaves a mob stuck or giving up, this library does
something else.

- **Floors are measured, not typed.** A cell is standable when a block's
  collision shape is under the middle of it. Air above a rail, a bamboo stalk,
  a cocoa pod or a trapdoor standing open along one edge is not ground.
- **Shapes are obstacles.** A trapdoor across the top half of a cell, a
  cauldron, scaffolding or an upright panel is judged by its collision shape,
  for walkers and flyers alike. A route goes over the top where there is room
  and around where there is not.
- **Head room is checked where the body is.** A jump needs room above the
  place it is made from, and stepping onto a slab or off a trapdoor needs it
  on the way across.
- **Jumps are the follower's own.** A mob jumps a block, or a block with a
  carpet on it. Anything taller is not offered as a step.
- **Floating mobs float.** The server applies no buoyancy, so the follower
  holds a floating mob at the water's surface, and it crosses a pool of any
  depth.
- **Swimmers avoid what they cannot swim through.** A waterlogged slab, leaf
  block or trapdoor is not open water.
- **A short search is not the last word.** See [[Getting Started]]: a budget
  that ran out is widened before a goal is called unreachable.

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
