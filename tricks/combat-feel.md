# Combat feel

[Back to the overview](../README.md)

Feel is hard to judge from a description, so the combat agent turned each complaint into a count. A bot played 15 to 30 fights, a script counted how often the problem happened, and judges compared short clips. Every change had its own switch.

Each prompt is a **template**, rewritten in general form from the work our agents did. The timings are common starting points for action games.

## Write one page on fight style first

Several agents touch a fight: combat, animation, effects, camera and interface. Before they started, the combat agent wrote a one-page brief. Its main points:

- A high, steady camera. Entering a fight is a short glide.
- Hit stop of about 40 to 140 ms, scaled to the strength of the blow.
- A brief camera push in the direction of the hit, gone within about 0.4 s.
- Clear gaps between silhouettes. Separate fighters with light and spacing before trying outlines.
- One effect per hit, no larger than the body it strikes.
- Slow motion only for rare, important kills.
- Control returns to the player quickly. Queue the next input and let it cancel recovery.

## Meet in open ground

**Goal.** The hero should not walk into the middle of a pack to hit an enemy in the back row.

![Hero and target meet in front of the pack](../media/combat/meet-in-front.jpg)

**Prompt template**

```text
When the hero attacks an enemy in the back row, bodies overlap. Prototype
three stagings: <idea 1>, <idea 2>, <idea 3>. For the best one, plan each
melee exchange: enemies in reach hold still, a rear enemy steps forward into
open ground, and its neighbors make room. Over <n> attacks, count overlapping
silhouettes and measure the time to contact.
```

**How it works.** A planner picks the meeting point for each exchange. The hero walks a shorter way and the target walks further, so the time to contact stays the same.

**What the judges said.** 26 to 4. Overlapping bounding boxes fell from 17 to 2 of 24 attacks. Lining enemies up in one column and only moving bystanders aside both failed as prototypes.

## Keep a clear line for ranged attacks

**Goal.** A projectile should not fly through another enemy.

![A layout with a clear line to each enemy](../media/combat/clear-line.jpg)

**Prompt template**

```text
For <ranged character>, choose among the candidate enemy layouts the one
where the line from the caster's hand to each enemy crosses no other enemy.
Measure from the hand. Count blocked lines before and after.
```

**What the judges said.** 18 to 0. Blocked shots in 13 bot fights fell from 19 to 3 of 124. A first version measured between body centers and left more lines blocked.

## Let hits push the hero back

**Goal.** A costly enemy turn should look costly.

![Hits drive the hero back and one number adds up the damage](../media/combat/driven-back.jpg)

**Prompt template**

```text
Several small enemy hits in one turn feel weightless. Grade the reaction by
the total damage of the turn. Let each hit push the hero back a little and
keep that ground until the turn ends. Show one number that adds up the loss.
Add no waiting time. Vote on each part separately.
```

**What the judges said.** Grading by the total won 18 to 3. The push and the summed number won 24 to 0. The average enemy turn grew by 7 ms.

## Send the last attacker home early

**Goal.** When control returns, every enemy should be back in place.

![The last attacker heads home as its blow lands](../media/combat/home-early.jpg)

**Prompt template**

```text
The last enemy to attack is still far from its place when the player gets
control. Start its return as soon as its blow lands. Count attackers that
are out of place at that moment, over <n> bot fights.
```

**What the judges said.** 17 to 0. The same idea later worked for the hero, who now heads home once no more attacks are possible. That won 18 to 0 and removed most of the rushed returns.

## Small changes that won

| Change | Votes |
|---|---|
| The next attacker waits further back, so enemies overlap less | 15–0 |
| Roughly double the knockback of ordinary hammer hits | 18–0 |
| 110 ms of hit stop on a heavy enemy hit | 13–1 |
| A minimum hit stop, camera kick and recoil for every stunning hit | 15–0 |
| Blocked hits still move the camera and the body a little | 18–0 |
| Spells that deal no damage still make the target react | 17–1 |
| A knocked-down enemy gets up where it fell and then walks home | 16–2 |
| Larger damage numbers, placed outside the body | 17–1 |
| Damage numbers avoid spots closer to another enemy | 18–2 |
| Show the name of an enemy move at the start of the turn | 18–0 |
| Dim the arena only on important hits, and only slightly | 16–2 |

## Watch the total waiting time

Each improvement added a little time. One round added 7.7 seconds of waiting over 24 fights. After many rounds, fights had become slower than in an earlier build.

**Prompt template**

```text
Measure the total time the player waits during <n> bot fights on fixed seeds,
in the current build and in <earlier build>. Break it down: input to hit,
length of one attack, enemy turn, pauses between turns. Win the time back by
shortening pauses and letting queued input cut in sooner. Keep hit reactions.
```

Running the fight clock 1.2 times faster, halving pauses and letting queued input cut in almost at once cut waiting by about a third. This was not put to a vote, because still frames do not show speed. A critic reviewed the faster pace afterward.

## What lost

- **Holding a finishing pose** for 0.2 to 0.4 s lost 5 to 13. The next attacker ran into the one holding.
- **Slower returns** lost several times. Judges preferred fighters settled in place when control came back.
- **Overlapping two events to save half a second** lost 4 to 14, because the first event lost its moment.
- **Acting out a skipped turn** with a failed lunge lost 0 to 18. A plain label and a short pause won 18 to 0.
- **A layout where every enemy is in reach** fixed the measured problem and still lost 4 to 14.

Three of these were the critic's top complaint. A better number does not overrule a lost vote.

## How to test feel

- Measure contact at 60 fps. At 20 fps the gaps look much larger.
- Align both clips on the same hit. One vote came out 7 to 5 because two clips had drifted apart. Aligned, it was 15 to 3.
- To check that weight reads from the bodies alone, film with effects and interface off and ask which blow is heavier.
- Test the pairs most likely to break: the largest and smallest creatures, and bodies with tails or capes.
- Frame sheets with printed times tend to favor the faster side.
