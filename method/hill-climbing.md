# Hill climbing

[Back to the overview](../README.md)

There was no single prompt that produced the game. Each agent improved its system in short rounds and kept a change only when it beat the current version.

```mermaid
flowchart LR
    A[Read notes, critique and requests] --> B[Pick the most valuable fix]
    B --> C[Build it behind a switch]
    C --> D[Test and capture in the game]
    D --> E{Critic or blind vote}
    E -- wins --> F[Merge and record]
    E -- loses --> G[Record the loss]
    F --> A
    G --> A
```

## One round

A round took roughly 30 to 90 minutes.

1. Read the notes, the latest critique and the request inbox.
2. Make the improvement with the highest impact.
3. Run it in the game, capture several screenshots and look at them.
4. Get a verdict from a separate [critic](critics.md) or a [blind vote](blind-votes.md).
5. Merge what passed. Report the result, the worst loss, the cost and what was not checked.

The [round template](../prompts/builder-round.md) has the full prompt.

## Habits that made rounds productive

- **One goal per round.** Stop after a near miss and one revision.
- **Start with what players see most,** such as the first fight.
- **Screen a few bold candidates** before building one out. Try a mild and a strong version, because the middle often wins.
- **Split a bundle.** Give each part its own switch and keep the parts that won. A change to 11 attacks lost 23 to 29, and [the one attack that kept winning](../tricks/animation.md#plant-the-feet-under-the-hips) later won 44 to 1.
- **Prototype a big leap** on a few scenes before committing to it.
- **Change approach after two flat rounds.**
- **Record rejected ideas with their votes** in the system's README, so no later agent repeats them.
- **Say how much of the game a win touches.** A great fix for one rare room matters less than a small one in every fight.

## When winning rounds add up to a worse game

Overnight, the lighting and surface agents kept winning. Individual lighting changes won 35 of 36, 30 of 30 and 32 of 33 votes. In the morning the owner played the new build and found it harsh.

![The same fight before and after a night of winning rounds](../media/method/drift.jpg)

In that first fight, local contrast on the floor had risen 93% and edge sharpness 139%. Across eight scenes, contrast was up 7% to 34%.

Three things combined:

- Agent judges lean toward sharper, higher-contrast images.
- Each vote compared a change only with the round before it.
- An earlier request for more detailed textures had raised grain and relief across the world.

### Finding the causes

An agent turned groups of changes off one at a time and measured how much of the increase went away.

![The same frame with groups of changes switched off](../media/method/isolate-causes.jpg)

| Group switched off | Share of the added local contrast removed |
|---|---|
| Raised paving | 32% |
| Texture grain and ground | 31% |
| New moonlight | 13% |
| Higher quality preset | 4% |
| All four, with one related change to the stones | 78% |

### Going back

The owner chose the lighting of an earlier build. Twelve lighting looks were switched off. Fixes that did not alter the look, such as fading lamps and clean pixels, stayed.

![Drifted lighting and the restored lighting in the same frame](../media/method/drift-camp.jpg)

![The same comparison in the first fight](../media/method/drift-fight.jpg)

### What changed afterward

- **Judges see the target.** Every judge gets pictures the owner likes and a description of that look. See [Calibrate the judges](blind-votes.md#calibrate-the-judges).
- **Whole frames decide.** Crops help find faults but no longer decide a vote.
- **A guard test holds the look.** It records dozens of settings that shape contrast. One large change fails, and so do several small steps in the same direction. Rendered views must stay within 15% of their recorded contrast.
- **Compare with the start.** Every few rounds, compare the whole build with the starting one, using a plain question.

The same slow drift showed up elsewhere. Ten rounds of small additions made the map labels about a third longer, and thirty combat tweaks added 10% more waiting. Pick the one or two numbers that describe the whole, and track them from the first round.
