# Planning Without the Follower

To feed your own movement system instead of the built-in follower.

```java
NavigationRequest request = NavigationRequest.builder(
                instance,
                entity.getPosition(),
                destination,
                entity.getBoundingBox(),
                BuiltinNavigationProfiles.forEntity(entity))
        .maxPathLength(64)
        .build();

PathResult path = new EntityPathfinder().findPath(request, SearchControl.NONE);

if (path.found()) {
    for (PathNode node : path.nodes()) feed(node.asVec());
}
```

`EntityPathfinder` searches every navigation mode, so the profile decides
whether this walks, swims or flies. `PathNode` positions are the entity
bottom-center; the first is the snapped start. An unreachable goal returns
`PARTIAL` with the best route found. A request refuses non-finite coordinates
when it is built.

Several destinations can share one frontier and one budget:

```java
PathResult result = new EntityPathfinder()
        .findPathToAny(request, candidates, SearchControl.NONE);
```

Reached alternatives rank by node count; if none is reached, the partial path
ranks by remaining Manhattan distance, then node count.

## Why a search stopped

`PathStatus` says what a search produced. `PathResult.stop()` says what ended
it, which is what decides whether retrying is worth anything.

| `PathStop` | Meaning |
| --- | --- |
| `REACHED` | reached; exactly the `FOUND` results |
| `FRONTIER_EXHAUSTED` | open set emptied with nothing withheld; unreachable from the start |
| `FRONTIER_TRUNCATED` | a budget, deadline or cancellation ended it with cells still open |
| `LENGTH_BOUNDED` | open set emptied only because `maxPathLength` withheld cells |
| `NOT_SEARCHED` | shed, invalid, or replayed from a cache |
| `TERRAIN_UNLOADED` | open set emptied, but the search ran into chunks that are not loaded |

Only `FRONTIER_EXHAUSTED` describes the world; the others describe your budget,
or, for `TERRAIN_UNLOADED`, the part of the world that is loaded.

```java
if (!result.found() && result.stop() == PathStop.FRONTIER_EXHAUSTED) {
    chooseAnotherGoal();          // no budget will ever reach this one
}
```

The controller republishes this as `routeStop()` and `targetUnreachable()`.
It also acts on it: at the end of a partial route whose search stopped on
`FRONTIER_TRUNCATED` or `LENGTH_BOUNDED`, it searches again at twice and then
four times the range before reporting the target unreachable. Driving your own
searches, that retry is yours to make with `maxPathLength` and
`maxVisitedMultiplier`.

## Reusable plans

`NavigationPlan` is immutable and does not retain the world, so cache it
against a revision you own and replay it without searching again.

```java
NavigationPlan plan = navigation.plan(request).join();
NavigationPlanCache<String> routes = new NavigationPlanCache<>(256);
routes.put("guard:a-to-b", worldRevision, plan);

routes.get("guard:a-to-b", worldRevision, guard.getPosition(), 0.5)
        .ifPresent(controller::follow);
```

Increment the revision after relevant block changes. Store A-to-B and B-to-A
separately: steps, falls, jumps, doors and costs are not symmetric.
