# Animation

[Back to the overview](../README.md)

From a high camera, a character is small and usually seen from the side. A pose that only works from the front has failed. Most of the wins below are procedural layers on top of existing clips, and each one came with a measurement taken from the bones.

Each prompt is a **template**, rewritten in general form from the work our agents did. The animations are built from a few captured frames.

## Rules for poses seen from above

- Every attack has its own stance and line of action. Two attacks should be told apart by silhouette.
- Push the extremes: wide stances, deep drops, long reaches.
- Keep the weapon and the off hand outside the torso's outline.
- Keep the chest partly open to the camera, so a cape does not become the whole silhouette.
- Anticipation is short and uses the whole body. The strike is clearly faster than the wind-up.
- Hold the finish briefly. The next input cancels the hold.
- Write down settled decisions, so that critics stop asking for the opposite.

## Keep sword and shield apart

**Goal.** In the idle stance, the sword crossed in front of the shield.

![The sword points below the shield](../media/animation/clear-stance.jpg)

**Prompt template**

```text
In <character>'s idle stance the weapon overlaps the shield on screen.
Measure the share of the blade that covers the shield in <n> scenes.
Try two poses that bring it to zero, for example the blade pointed at the
enemy below the shield, and the blade upright beside the hip. Screen both
with judges before building one out. Check the transition into other moves.
```

![The same stance in another place](../media/animation/clear-stance-2.jpg)

**What the judges said.** 55 to 0. Before, 28% to 60% of the blade covered the shield. The upright alternative tied 6 to 6 in screening, because the blade got lost against dark ground.

## Make the idle stance look ready

**Goal.** Players look at this pose longer than any other.

![A ready stance with the blade raised](../media/animation/ready-stance.jpg)

**Prompt template**

```text
<Character> looks passive while waiting in a fight. Add a layer over the idle
clip: raise the weapon, turn toward the enemy, breathe, shift weight, and
reset the guard every few seconds. Keep the feet planted. Release the layer
quickly when a move starts and blend it back in during recovery.
```

**What the judges said.** 40 to 0 for two melee characters. The complaint had come from the critics of three other systems.

## Exaggerate the run

**Goal.** A run should show weight from far away.

![A run with more bounce and lean](../media/animation/run.gif)

**Prompt template**

```text
Give <character>'s run more weight without changing its speed. Lean into the
stride, drop further onto each foot, lift the knee higher and swing the arms
wider. Report hip travel and knee height over one cycle. Vote per character.
```

**What the judges said.** 31 to 0. Vertical hip travel went from 10 cm to 19 cm. The same layer on a heavier character passed narrowly, but the critic preferred the old run, so that character kept it.

## Shorten overstretched stances

**Goal.** Stop the front foot from reaching too far ahead before contact.

![Shorter, steadier footing during attacks](../media/animation/footing.jpg)

**Prompt template**

```text
During attacks, <character>'s stance stretches too far. Measure how far each
ankle is from the hips before and at contact. Pull the feet in, gather the
front foot sooner, and hold downward cuts with the blade toward the enemy.
```

**What the judges said.** 37 to 2. Judges saw a defect in 6 of 45 views, down from 32.

## Plant the feet under the hips

**Goal.** When the game pushes a character forward to reach a target, the feet should end up under the body.

![Feet planted under the hips after an overhead strike](../media/animation/planted-chop.gif)

**Prompt template**

```text
After <attack>, place <character>'s feet around the spot where the hips come
to rest. Let the hips carry forward a little after contact. On the way back,
the hips lead and the feet follow. If a change across all attacks fails,
vote per attack and keep the ones that win every time.
```

**What the judges said.** The first version changed all 11 attacks and lost 23 to 29. One judge wrote that the rear shin lay flat on the ground. Over four more rounds, only the overhead strike won every time. Shipped alone, it won 44 to 1.

## Replace a slide with a short hop

**Goal.** Very fast returns looked like sliding.

![A low backward jump replaces a slide](../media/animation/back-jump.gif)

**Prompt template**

```text
When <character> has to return in under <time>, play one low backward jump.
The foot nearer the enemy pushes off, the other lands first, and the knees
bend on landing. First count how many returns in normal play are that short.
```

**What the judges said.** 29 to 4. A higher first version got only 21 to 14, because the character seemed to float above his shadow.

## Loosen stiff limbs in a fall

**Goal.** A creature knocked through the air held its legs straight.

![Loose legs during a fall](../media/animation/loose-legs.gif)

**Prompt template**

```text
Before changing <creature>'s fall, have a fresh critic find the cause of the
stiffness. Then drive each limb with a spring in its own joint while in the
air. On the way down, swing the limbs toward a rest pose chosen per fall and
let them settle. Settle the spine and neck before touchdown.
Measure the share of frames with straight legs.
```

**What the judges said.** 30 to 0 on fresh seeds. The share of samples with straight legs fell from 48% to 2%. The critic had warned that more hand-keyed falls would repeat the same fault.

## Get up in stages

**Goal.** A knocked-down animal snapped back to its feet in 0.2 s.

![A staged get-up](../media/animation/get-up.jpg)

**Prompt template**

```text
<Creature> pops back up after a knockdown. Keep the body anchored while the
game turns it, and author a staged rise of under a second. Report the largest
movement in a single frame.
```

**What the judges said.** 27 to 0. The largest move in one frame fell from 68 cm to 9 cm.

## Other lessons

- **Falls start at the hips.** Dropping the hips from the first frame, with one foot holding, won 24 to 0.
- **Judge motion as a sequence.** One strike lost on single frames and won 18 to 0 as a sequence.
- **Revise once.** A hit reaction tied 21 to 19 because the blade swung across the shield. The revision won 39 to 1.
- **Do not rush recovery.** Shorter recovery lost 1 to 9.
- **Render only the frames judges need.** Skipping the rest makes capture much faster.
