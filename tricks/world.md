# World building

[Back to the overview](../README.md)

With a fixed camera high above the ground, a place has to read in one glance. The agents got the best results when they designed each place for that camera and built landmarks from many simple, modeled parts.

Each prompt is a **template**, rewritten in general form from the work our agents did.

## Build landmarks at the size the camera shows

**Goal.** A landmark beside a fight should fit in the frame and still look full size.

![A low, wide crypt built for the camera](../media/world/low-crypt.jpg)

**Prompt template**

```text
<Landmark> was scaled down to fit beside the fight, and now its doorway is
half the hero's height. Replace it with a low, wide model built at the size
it is drawn. Keep openings tall enough for the hero and the top below
<height>. Build it stone by stone from simple parts. Spread its low side
toward the fight and keep the fire at the outer end. Add no lights.
Judge whole frames on fresh seeds.
```

**How it works.** An earlier round had moved tall landmarks to the side of the fight and shrunk them to about 40%. That fixed the cropping and created a new problem: doorways about one meter tall. The new models have openings around two meters tall under a top below three meters. They are assembled in code from many cut stones, arches and roof tiles.

![A gate rebuilt the same way](../media/world/low-gate.jpg)

**What the judges said.** 33 to 0. The new crypt uses 9,200 triangles where the old one used 12,000.

## Rebuild one family of props in the same manner

**Goal.** Once one model proves the approach, carry it to the rest.

![A mound rebuilt as a stone kiln](../media/world/kiln.jpg)

**Prompt template**

```text
Rebuild <list of landmarks> in the manner of <approved model>. Keep each
footprint and light. Give each one a clear silhouette and two or three
props that show what it is for. Shrink a model slightly where its top would
cross the edge of the frame. Report votes per landmark.
```

![A rebuilt bell tower](../media/world/bellcote.jpg)

![A rebuilt memorial stone](../media/world/memorial.jpg)

**What the judges said.** The first batch of five won 38 to 0. Judges saw a plain, crude or misplaced landmark in 30 of 39 views before and in none after. A second batch won 30 to 0. Most new models use fewer triangles than the ones they replaced.

## Mark each point of interest with one group

**Goal.** The player should recognize a place from its props before reading any label.

![One group of props marks the place](../media/world/prop-group.jpg)

**Prompt template**

```text
Give each <point of interest> in <area> one group of props that shows what
the place is, for example <a fishing pier with nets> or <a cart of ore at a
mine entrance>. Stand the group off the path and keep the walking line clear.
```

![A second group](../media/world/prop-group-2.jpg)

**What the judges said.** 24 to 0. Later rounds upgraded single groups. A building made for one place replaced a generic prop and won 12 to 0. A larger shelter replaced a simple tent and also won 24 to 0.

![A building made for the place replaces a generic prop](../media/world/press-house.jpg)

![A larger shelter replaces a simple tent](../media/world/hut.jpg)

## Put a landmark where the eye needs one

**Goal.** Give an empty spot or a crossing a clear center.

![A small crypt behind a row of graves](../media/world/crypt.jpg)

**Prompt template**

```text
<Place> has no focal point. Add one landmark behind it, such as <building>,
with a few readable details: <detail 1>, <detail 2>, <detail 3>.
Keep it off the ground that gameplay and scripted scenes use.
```

**What the judges said.** The crypt won 20 to 4. A timber frame and a signpost at a crossroads won 23 to 1.

![A timber frame and signpost mark a crossroads](../media/world/crossroads.jpg)

## Show the state of a place in its shape

**Goal.** An abandoned building should look abandoned from far away.

![A windmill with torn sails and a broken roof](../media/world/windmill.jpg)

**Prompt template**

```text
Make <building> look <abandoned>. Change its silhouette and large features:
dark windows, a broken roof, torn cloth, ivy. Tell the judges what the place
is meant to convey, and ask which version conveys it better.
```

**What the judges said.** 24 to 0, when judges were told that the people who lived there had left.

## Shift the camera to keep tall landmarks in view

**Goal.** Keep roofs inside the frame.

![The camera shifts toward a tall landmark](../media/world/camera-framing-2.jpg)

**Prompt template**

```text
Near the tall landmarks of <area>, shift the camera up to <distance> toward
them so their roofs stay in view. Ease the shift in and out. Leave small
places that already fit the normal view alone.
```

![The same camera shift at another landmark](../media/world/camera-framing.jpg)

**What the judges said.** 36 to 0.

## Rules that held up

- **Compose for the fight camera.** Hand-made templates for a few clearings in a generated map fix where roads leave and where the landmark stands, in screen space. Three such templates won 8 of 8, 7 of 8 and 8 of 8 blind pairs. Two others fell short and stayed off.
- **Group props and leave quiet ground between them.** One lit group along a road beat evenly spaced clutter 28 to 2.
- **Keep the floor behind fighters calm.** Put fires to the side, and let nothing tall cross a fighter.
- **Leave a margin at the top of the frame.** The camera in a live fight often showed more ground than the layout code expected.
- **Judge on several seeds.** One layout went 4 to 8 on one seed and 10 to 2 on another.
- **Test a critic's fix.** A critic called the round arena floor the worst weakness. Replacing it got 1 vote of 30.
- **Avoid rebuilding a whole area with rough stand-ins.** A farm rebuilt in one go got 12 of 30 votes.
