# Seeing the Path

"Why did it walk *there*?" is a question you can answer by looking.

```java
PathDebugRenderer renderer = new PathDebugRenderer();

// From the tick thread, as often as you want to see it.
renderer.render(controller);
```

Nodes are coloured by role:

| Colour | Meaning |
| --- | --- |
| `WAX_ON` | already walked |
| `HAPPY_VILLAGER` | still to walk |
| `FLAME` | the node it is heading for now |
| `ELECTRIC_SPARK` | reached by a jump or a climb |

Pick your own particles and density:

```java
new PathDebugRenderer(
        Particle.CRIT,            // walked
        Particle.END_ROD,         // remaining
        Particle.SOUL_FIRE_FLAME, // current
        Particle.COMPOSTER,       // jump or climb
        2);                       // particles per node
```

## Drawing a plan you have not followed yet

```java
NavigationPlan plan = navigation.plan(request).join();
renderer.render(instance, plan);
```

## Only while debugging

Particles go to everyone who can see the instance, and it is one packet group
per node. Render the mob you are investigating, not all of them:

```java
navigation.eventNode().addListener(PathComputedEvent.class, e -> {
    if (e.getEntity().getUuid().equals(watched)) renderer.render(e.controller());
});
```

Nothing about navigation depends on the renderer; it reads the published route
and sends particles.
