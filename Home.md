# Pathfinding

Entity navigation for [Minestom](https://github.com/Minestom/Minestom).
Searching runs off the tick thread, following runs on it, and you never wait
for a path.

```java
NavigationSystem navigation = NavigationSystem.create();   // once per server

EntityNavigationController controller = navigation.controller(mob);
controller.moveTo(destination);

controller.tick();      // every tick, from the entity/instance tick thread
```

That is the whole everyday API. Everything else is opt-in.

## Install

```kotlin
repositories { maven("https://reposilite.atlasengine.ca/public") }
dependencies { implementation("ca.atlasengine:pathfinding:13.1.0") }
```

Latest version: [reposilite.atlasengine.ca](https://reposilite.atlasengine.ca/#/public/ca/atlasengine/pathfinding)

## Where to go

**Start here**

1. **[[Getting Started]]** — move a mob, read its state, handle arrival
2. **[[Reacting to Navigation]]** — one listener for every mob you own
3. **[[Seeing the Path]]** — draw the route in particles while you debug

**Shaping behaviour**

4. **[[Zones and Influences]]** — keep mobs out of a sphere, price a swamp, pin them to roads
5. **[[Jumping, Climbing and Doors]]** — gaps, ladders, and mobs that open every door, gate and trapdoor
6. **[[Custom Mobs]]** — your own terrain costs, capabilities and block types

**Going deeper**

7. **[[Terrain and World Changes]]** — what is walkable, and replanning when the world moves
8. **[[Planning Without the Follower]]** — drive your own movement from a route
9. **[[Running at Scale]]** — worker pools, backpressure, metrics to alarm on
10. **[[Shared Mesh]]** — one route field for a crowd converging on a target

**Reference**

- **[[Packages]]** — where everything lives

## Demo

```
../Minestom/gradlew runExamples
```

Join `localhost:25565` and type `/nav`: `walk`, `chase`, `jump`, `doors`,
`climb`, `swim`, `fly`, `custom`, `crowd <n>`, `shed`, `metrics`, `stop`.
