# Performance

[Back to the overview](../README.md)

The first playable build ran at about 12 fps on a laptop, and every automated test had passed. A few dedicated agents then worked on speed alongside the builders. Within several rounds, every measured arena held 60 fps on the same laptop.

The agents ran on cloud machines without a GPU. They counted draw calls, triangles, lights and shader variants there, and a short benchmark ran on real hardware about once an hour.

Each prompt is a **template**, rewritten in general form from the work our agents did.

## Find the fixed cost first

**Goal.** Learn whether a lower resolution can reach the target at all.

**Prompt template**

```text
The game runs at <fps> on <hardware> and must hold 60 fps. Measure GPU frame
time at two or more resolutions in the same scenes. Split it into a fixed
part and a cost per million pixels. Then switch off one feature at a time
(shadows, lights, fog, post-processing) and report what each costs.
Propose a frame budget per system.
```

**What we found.** A rough early estimate put about 25 ms of each frame in work that did not shrink with resolution, mostly shadows and lights. Lowering resolution alone could never reach 16.6 ms.

| In the starting area | Before | After |
|---|---|---|
| Active lights | 40 | 15 |
| Lights casting shadows | 4–6 | 1–3 |
| Visible draw calls | 527 | 304 |
| Shadow draw calls | 477 | 182 |
| Multisample antialiasing | 4x | off |

## Budget pixels and let a governor adjust them

**Prompt template**

```text
Limit the number of 3D pixels at any window size and upscale the result.
Keep the interface at native resolution. Add a governor that lowers the
pixel count when GPU time stays over <ms> and raises it again when there is
room. Ignore brief spikes at transitions and after menus. Double the wait
before climbing each time a climb fails.
```

**How it works.** The default preset started at 1.5 million pixels with spatial upscaling. The governor took several rounds to settle. It reacts at once to heavy overload, waits about 1.5 s on mild overload, and forgets old frames after a menu closes.

## Fake most of the lighting in one pass

**Prompt template**

```text
Replace <expensive effects> on the default preset with one full-screen pass
that draws fog, light shafts, glow around lamps, bounce light, cheap
occlusion and soft shadows under characters. Allow at most <n> local lights
and <m> shadowed ones. Keep features fixed within a preset, so a change of
mood compiles nothing.
```

On the default preset at most 12 local lights are on and at most three cast shadows. Volumetric fog, screen-space reflections and global illumination are off.

## Stop redrawing shadows that did not change

**Prompt template**

```text
Count shadow draw calls per frame in a scene where nothing moves. It should
be near zero. Find what forces shadow maps to redraw and fix each cause.
Confirm each one in an empty test scene.
```

**What we found in Godot.** Two separate faults kept shadows redrawing, and fixing either one alone changed nothing.

- Using the built-in `TIME` in a vertex shader marks a mesh as animated. Wind in a few leaf cards made every nearby lamp redraw its shadow each frame. Wind now runs on its own uniform.
- Some regions of the shadow atlas had a single tile. An omni light needs two, so the engine kept trying to move it and redrew it every frame.

With both fixed, shadow draws for static scenery in the starting area fell from 16 to 0.

## Remove the one feature that multiplies every shader

**Prompt template**

```text
Count compiled shader variants on a cold start. Find which engine features
add variants to every shader in the project. For each, list the materials
that use it and replace it with a cheaper approximation if players cannot
see the difference. Add a check that fails when the feature comes back.
```

**What we found in Godot 4.** If a single shader writes `SSS_STRENGTH`, even with a value of 0, the Forward+ renderer builds 28 variants of every 3D shader where 8 were enough. Two skin shaders used it. After they switched to wrapped diffuse lighting, scene shader variants fell from 1,624 to 488. Global illumination, lightmaps, TAA and temporal upscaling can bring the same cost back.

## Merge small shaders

![Three particle effects before and after merging into one shader](../media/performance/merged-particles.jpg)

**Prompt template**

```text
Merge <related effect shaders> into one. Use premultiplied alpha so one
shader can draw both added light and shade. Give all meshes the same vertex
layout. Render both versions and count the pixels that differ.
```

Three particle shaders became one, and 3 of 840,000 pixels differed by one level. A different vertex layout on one mesh had made the engine compile the merged shader twice.

## Schedule background work

**Prompt template**

```text
List every frame over 50 ms in a recorded session and find what ran in it.
Move that work to loading, to a worker thread, or to a moment when a menu is
open. While the player moves, start background jobs only for what comes next.
```

- **Compile jobs.** 11 of 12 long frames while walking happened during background shader compilation for later content. Allowing only urgent jobs cut the jobs started while walking from 147 to 4 over nine simulated sessions.
- **First use.** Most CPU hitches were something loaded or built on first use: an enemy mesh, a dialog panel, two missing textures. Preparing them ahead on worker threads cut frames over 50 ms from 8 to 2.5 per session in headless runs.

## Spend spare frame time on what players see

![More pixels and antialiasing on a faster machine](../media/performance/spare-time.jpg)

**Prompt template**

```text
On <faster hardware> the game has <ms> to spare at 60 fps. List candidate
upgrades with their measured cost and evidence that players can see them.
Pick the set that fits in <budget>. Leave out anything without evidence.
```

More pixels, antialiasing and a softer shadow filter made the cut. Sharpening, larger shadow maps and extra lights did not.

A custom ambient occlusion pass is the counterexample. A rough prototype won 10 of 12 votes on three scenes. The finished version lost 3 to 18 on ten new scenes, because dark legs and cast shadows read worse on the darker floor.

![A dropped ambient occlusion pass](../media/performance/occlusion.jpg)

## "Sluggish" is not always frame rate

When a later build felt sluggish, GPU time had grown 2.5 times on a higher preset. Thirty small combat improvements had also added 10% more waiting, and the owner had switched to a slower character. Nobody had recorded frames during that session. Test builds now log frame times in normal play. See [Watch the total waiting time](combat-feel.md#watch-the-total-waiting-time).

## Rules that held up

- Give each system a budget and check it in tests that need no GPU.
- A speedup that visibly hurts the picture is dropped. Ties go to the faster version.
- Alternate old and new builds in one sitting. One run on battery read 5% to 12% slower.
- Compare with the first build as well as the last. Many cheap additions add up.
- Headless tests skip some loading work, so confirm hitches in the real game.
- Pay for new features by removing old ones. Several [lighting tricks](lighting.md) remove other light shafts to cover their cost.
