# Jumping, Climbing and Doors

All three are opt-in and never inferred from terrain. A mob does them because
you said so.

## Platform jumping

Independent of ordinary step height.

```java
PlatformJumpCapabilities jump = PlatformJumpCapabilities
        .acrossGaps(2)      // two unsupported cells
        .withRise(1)
        .withDrop(2);

NavigationProfile jumping = base.withGroundCapabilities(
        base.groundCapabilities().withPlatformJump(jump));
```

Per request instead of per mob:

```java
controller.moveTo(target, NavigationModifiers.builder()
        .platformJump(jump)
        .build());
```

`PlatformJumpCapabilities.builder()` names every limit when the factories do
not cover it.

- A distance of two crosses exactly one unsupported cell.
- One atomic `JUMP` edge is emitted; the bounding box is validated along the
  arc, arc length is charged to the budget, and the world is rechecked
  immediately before launch.
- Distance is measured between graph anchors (minimum footprint corners), so a
  multi-cell footprint must add the cells it straddles: a 2x2 mob crossing two
  cells travels three anchors.
- Edges are generated only for open gaps with full-block takeoff and
  full-footprint landing. Carpets, slabs, stairs, snow, walls and doors stay
  ordinary walk and step edges.
- A partial route ends on a supported landing, never a midair sample.

## Planned climbing

Standard ground A* generates no vertical edges through ladders, vines or
aligned open trapdoors, so built-in profiles keep this off.

```java
controller.moveTo(target, NavigationModifiers.builder()
        .climbables(ClimbableCapabilities.bothDirections(1.0))
        .build());
```

`ascendOnly(...)` and `descendOnly(...)` restrict direction; each takes the
vertical edge-cost multiplier. Plans contain `CLIMB` nodes and pass straight to
`controller.follow(plan)`. Entry, vertical motion, top exit, broken columns,
direction restrictions, ladder-facing offsets and the bounding box are all
validated.

To a mob that does not climb, a ladder is a thin plate on one side of its
cell: it walks past where its body fits beside the plate and never through
it. Scaffolding is solid to everyone. Minestom gives it a full collision
frame, so it is stood on and walked around, not climbed.

## Doors, gates and trapdoors

What a mob may open is a set of block families:

| `OpenableBlockFamily` | Blocks |
| --- | --- |
| `DOOR` | wooden and copper doors |
| `TRAPDOOR` | wooden and copper trapdoors |
| `FENCE_GATE` | every fence gate |
| `IRON_DOOR` | the iron door |
| `IRON_TRAPDOOR` | the iron trapdoor |

`STANDARD` is `DOOR` alone, and is what built-in door-opening mobs use.
`EVERYTHING` is all five: a mob no door, gate or trapdoor keeps out.

```java
// One trip
controller.moveTo(target, NavigationModifiers.builder()
        .blockManipulation(BlockManipulationCapabilities.EVERYTHING)
        .canPassDoors(true)
        .build());

// Always, and tidy about it
MobTraversalProfile polite = MobTraversalProfile.builder("polite")
        .from(base.mobProfile())
        .blockManipulation(BlockManipulationCapabilities.EVERYTHING.closingBehind())
        .build();

// Pick families
BlockManipulationCapabilities.of(OpenableBlockFamily.DOOR, OpenableBlockFamily.FENCE_GATE);
```

- The planner routes through a closed block of a family the mob opens, and
  the follower sets it open as the mob arrives. Nothing else is touched: a mob
  with `DOOR` and `TRAPDOOR` still treats iron as a wall.
- A door opens as one thing. A mob too short to reach the upper half still
  opens both halves.
- Flying mobs open what is in their way too.
- Opening a trapdoor stands it upright. The planner reads every openable in
  the state the follower leaves it in, so a route never goes through a panel
  the mob's own opening would put across it.
- `closingBehind()` closes what the mob opened once it has passed; a door left
  outside the configured close range is forgotten rather than closed.
- To a mob that does not open it, an openable is terrain: a closed door is a
  wall, a trapdoor lying flat is walked over, and one standing upright is
  hopped only where there is head room to do it.
- Minestom has no redstone, so nothing but your own code decides who opens an
  iron door. The iron families are that decision.

