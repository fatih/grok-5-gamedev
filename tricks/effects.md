# Visual effects

[Back to the overview](../README.md)

An effect has to feel strong and still leave the fighters visible. The effects agent judged every change on short sequences of frames from live fights, and kept the old version behind a switch so both could be filmed in the same moment.

Each prompt is a **template**, rewritten in general form from the work our agents did. The animations are built from a few captured frames, so they play slower and choppier than the game.

## Grow and break ice around a body

**Goal.** Replace a few flat shards with ice that has depth, grows in and breaks apart.

![Ice grows around an enemy and breaks apart](../media/effects/ice.gif)

**Prompt template**

```text
Rebuild the ice effect around <enemy>. Use a few uneven clusters, each with
one leading spire and shorter ones fanning out from its foot. Put tall spires
behind and beside the body and short ones in front. Fake depth by reading
cracks at several depths and shifting them with the view.
Let the clusters rise one after another. When the effect ends, show cracks
for a moment, then let the pieces fly, land and hop once.
Keep the effect attached when the enemy moves. Stay within <n> draw calls.
```

**How it works.** Cracks at three depths shift with the camera, so the ice looks deep without sampling the frame behind it. The floor frost, mist and glints share one draw call. The whole effect costs two draw calls, one fewer than before.

![Four frames of the same ice effect](../media/effects/ice.jpg)

**What the judges said.** 44 to 0. Pale, milky ice turned grey under the color grade and was dropped early. A floor with a soft, ragged outline looked like a puddle.

## Give a shield a clear shape and a clear ending

**Goal.** A defensive effect should grow out of the shield, read on any floor and leave cleanly.

![A crescent barrier grows from the shield and breaks apart](../media/effects/barrier.gif)

**Prompt template**

```text
Rework the barrier effect for <character>. Draw a broad crescent with a
heavy outer rim, a simple drawn pattern and a color ramp that never reaches
white. Let it grow out of the shield and open from the middle to the tips.
Break it into fragments from the tips inward at a steady pace.
Add a narrow shadow behind it so it reads on bright floors. Make it slimmer
when an enemy stands close. Screen three different candidates first.
```

**How it works.** The mesh covers only the ring where the crescent lies, which saves fill cost. Each cast leans a little differently and breaks in its own pattern.

![Four frames of the barrier](../media/effects/barrier.jpg)

**What the judges said.** This took several rounds. Critics called the first metal crescent a flat plate. A soft barrier of light beat it 40 to 0. When judges were also warned about haze, they called that soft barrier smeared and milky, and it won only 13 of 24. The version above joins the color of the soft one with the outline of the hard one and won 40 to 0.

## Put the hit where the blade lands

**Goal.** The slash should cross the point of contact.

![The slash crosses the point of contact](../media/effects/contact.jpg)

**Prompt template**

```text
Measure the distance between where <weapon> touches the target and where the
hit effect is drawn. Move the effect to the contact point, held near the
torso. Limit its angle on screen so it stays below the health bar.
Let it follow part of the target's recoil and gather the brightest light at
the contact point. Vote on light and heavy hits separately.
```

**What the judges said.** Light hits won 23 to 1. The same change on heavy hits got only 11 of 24 votes, so heavy hits kept their old effect.

**What we learned.** Before changing anything, the agent redrew the same frame with one layer hidden at a time. Most of the white flash came from another system's effect, and a stray streak was aimed at the enemy's starting position.

## One sweep across a group

**Goal.** An attack on every enemy should read as one swing that hits each of them.

![One sweep that marks every enemy](../media/effects/sweep.jpg)

**Prompt template**

```text
For <attack on all enemies>, draw one crescent that turns around the
attacker's current position, travels with the blade for about a quarter of
a second and passes behind the attacker. Give each target a short cut through
the torso that continues the direction of the cut before it.
Keep these cuts at full strength even when several effects are on screen.
```

**What the judges said.** 36 of 40. The first version was larger and lasted longer, and won only 11 of 40. Judges said the arcs were too big and stayed too long.

## Fire in three rounds

Fire shows how hill climbing works on one asset. Each round changed the same four or five flame sheets and added no shader.

### Round 1: a smaller core

![A smaller hot core and separated tongues](../media/effects/brazier-core.gif)

**Prompt template**

```text
Small fires burn out to white. Halve the width of the hot core and map heat
to brightness after exposure, so the body stays orange. Let hot flame hide
the sheets behind it. Move the side sheets apart and give each its own rhythm.
Derive height, width and lean from the fire's position.
Count near-white pixels around each fire before and after.
```

**What the judges said.** 30 of 40. Judges saw a blown-out or flat fire in 7 of 40 votes, down from 22.

### Round 2: taller tongues

![Two tall tongues over a narrower base](../media/effects/tall-tongues.gif)

**Prompt template**

```text
Make the leading flame taller and narrower, with one side flame nearly as
high. Keep heat toward the tips. Run two wavering dark seams up from the base.
```

**What the judges said.** 39 of 44. A newly simulated fire, baked and drawn on one sheet, only tied 4 to 4 in screening.

### Round 3: fix it together with lighting

![A golden core after lighting stopped dimming flames](../media/effects/golden-core.jpg)

In some fights the color grade turned flame cores grey, so the fire had to stay deep orange. Once the lighting agent [protected flames from the grade](lighting.md#protect-flames-and-spells-from-the-color-grade), the fire could have a golden core again. That won 40 to 0.

### Large fires need their own treatment

![A livelier bonfire](../media/effects/bonfire.jpg)

The treatment for small fires made the large bonfire wider and paler. A separate version kept its layout, added motion, doubled the contrast of the folds and eased off the hottest parts before they turned white. It won 44 to 0. A harsher first attempt fell short at 25 to 19.

## More techniques that won

- **Open a hole in large effects.** Area fire thins out over each body it covers, using the depth buffer, and the opening follows the body. Keeping all flame off bodies above the shins won 36 to 0. Moving the blast aside and adding small bursts behind each body had lost 6 to 30.
- **Fake the light that effects cast.** One soft light per effect multiplies the floor under it, so the floor keeps its shading. Nearby lights share a ceiling, which prevents flashes. Over 25 abilities, engine lights dropped from 15 to 1. It won 40 of 44.
- **One draw call per impact.** The slash, sparks and debris of a hit are cached as one mesh and moved in the vertex shader.
- **Limit an effect to the cases it helps.** A tilted heavy slash lost 17 to 20 across all enemies. Applied only to steep cuts on upright enemies, it won 30 of 40.

## Rules that held up

- One clear effect per hit, with a hot core and a quick fade.
- Show weight through shape and timing. Bigger and longer effects were called oversized.
- Tie each effect to its source. Claws should not draw sword arcs.
- Choose angles in screen space. A slash that follows the true swing can run into the legs or the health bar.
- Ask judges about one named defect, such as "the effect hides a fighter", and count it on both sides.
