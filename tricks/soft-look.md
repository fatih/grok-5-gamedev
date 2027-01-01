# A soft, painted look

[Back to the overview](../README.md)

Early on, the textures looked too sharp and crunchy, and the game was tiring to look at. Later the owner asked for a soft, painted look: warm light, mist, calm ground and painterly detail. This page covers how the agents got there.

Each prompt is a **template**, rewritten in general form from the work our agents did.

## What makes a surface look crunchy

- Noisy scanned textures
- Normal maps set too strong
- Added local contrast and sharpening
- Sparkling highlights
- Hard-edged masks for wear and dirt

The rule that worked: **calm the broad areas and keep detail at the focal points.** A painted look still has clear shapes. Blur is a different failure, and judges punish it too.

## Calm the ground under the fighters

**Goal.** The floor should support the fighters and stop competing with them.

![Calm ground in the first fight](../media/soft-look/calm-ground.jpg)

**Prompt template**

```text
The ground in <area> is too harsh. Strong grain and raised paving with dark
gaps make fights look hard. I want calm ground that looks painted, like
<reference pictures>. Try two versions: one halfway there and one all the way.
Reduce grain and relief, use flat paving with gentle joints, and keep the
average brightness. Measure local contrast and edge sharpness in the same
views before and after. Have judges compare whole frames.
```

**How it works.** This change went back to the grain, relief and flat paving of an earlier build that the owner liked. The sharper ground had grown over several rounds, and each step in it had won a vote. The code for raised paving left the ground shader, so frames also got cheaper.

| View | Change in local contrast |
|---|---|
| First fight | −41% |
| Field | −18% |
| Woods | −19% |
| Indoor hall | −11% |

Brightness stayed about the same, and edge sharpness fell by 24% to 54%.

![Calm ground in a field](../media/soft-look/calm-ground-field.jpg)

![Calm ground in the woods](../media/soft-look/calm-ground-wood.jpg)

![Calm ground indoors](../media/soft-look/calm-ground-hall.jpg)

**What the judges said.** Judges who saw whole frames and two pictures the owner liked chose the calm ground 14 to 1. Shortly before, sharper carvings had won 30 to 0 on zoomed crops, against the owner's taste. That is why judges now see [whole frames and examples of the target look](../method/blind-votes.md#calibrate-the-judges).

## Soften rocks

**Goal.** Rocks should sit in the scene with broad, even shapes.

![Rounded rocks with even shading](../media/soft-look/calm-rock.jpg)

**Prompt template**

```text
Soften the rocks in <area>. Prefer rounded shapes over broken blocks.
In the shader, pull the stains of the scanned texture toward its average
color, hold down pale tops, and reduce relief and shine. On steep slopes,
sample the texture at a coarser level with less contrast.
Test the shape change and the shading change separately.
```

**How it works.** Rounded boulders came back, and one shader step evens out their color. The step reads one texel per rock pixel, where the earlier sharpening read three. Over six rocky views, local contrast fell 16% and edge sharpness 25%.

![Softer rocks in a second view](../media/soft-look/calm-rock-2.jpg)

![Softer rocks and slopes](../media/soft-look/calm-rock-3.jpg)

**What the judges said.** 16 to 1, with one "same". The rounded shapes alone lost one view because the stone looked blotchy. Keeping the broken blocks with softer shading nearly tied the rounded ones, 8 to 7, and judges called the blocks boxy.

## Give built things their detail back

**Goal.** Calm ground, detailed props.

![Detail restored on props](../media/soft-look/built-detail.jpg)

**Prompt template**

```text
Calming the ground also removed detail from crates, roofs and walls.
Split materials into two groups. Ground, natural rock and floors stay calm.
Built props, buildings and walls get their grain, relief and worn edges back.
Add no texture reads.
```

**How it works.** The shared shader checks which group a material belongs to. The change touches 7% of a frame, and edge sharpness there rose 16%.

![Detail restored on a building](../media/soft-look/built-detail-2.jpg)

**What we learned.** A global filter is a blunt tool. The same lesson came up with clothing, where repainting each garment by hand beat a blanket filter with 25 of 27 votes.

## Lower the relief of the terrain

**Goal.** Less bumpy ground in side areas, with props left sharp.

![Calmer terrain relief](../media/soft-look/calm-relief.jpg)

**Prompt template**

```text
Lower the strength of the ground relief in <area> to about 60% and soften
the light with it. Props keep their detail.
```

**What the judges said.** 36 to 0.

![Calmer terrain relief in a second area](../media/soft-look/calm-relief-2.jpg)

## Make generated patterns look laid by hand

**Goal.** Perfect rings of identical stones look stamped from a mold.

![A floor that looks laid by hand](../media/soft-look/hand-laid.jpg)

**Prompt template**

```text
The generated stone floors under fights look copied from one mold.
Redraw them so they look laid by hand: let rows wander a little, lean the
joints, wear the corners round, and let carved lines break off and wear down
on one side. In the shader, bend each floor slightly and weather a different
side per location. Replace the old textures so memory stays the same.
Confirm the result on fresh seeds.
```

![The same treatment on another floor](../media/soft-look/hand-laid-2.jpg)

**What the judges said.** Six floors won 30 to 6 and 34 to 1. Local contrast did not change, so the gain came from shape alone. One floor won 12 to 0 and then lost 2 to 4 on fresh seeds. It kept its old version.

## Other lessons

- **Stop before it looks waxy.** Smoother skin lost 1 to 26 and blurred icons lost 0 to 15.
- **Structure can return in a soft style.** Flat stone floors with one simple carving replaced smeared bare earth under some fights and won 32 to 1.
- **Keep neighboring materials close in value.** A courtyard floor with pale, cold slabs against speckled moss scored 25 to 11. The revision, with stone and moss closer in value, won 35 to 1.
- **Check motion.** Compare how much the picture changes between frames under a moving camera. More detail often means more shimmer.
- **Hand-made art can still look AI-generated.** Gloss, glow everywhere, meaningless ornament and repeated cutouts cause that. The first fix overcorrected into small, flat, toy-like icons.
- **Test the vote question itself.** A good question for surfaces rejects both an over-sharpened control and a blurred one.
