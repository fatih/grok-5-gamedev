# Blind votes

[Back to the overview](../README.md)

A blind vote decides whether a change stays. Several fresh agents compare old and new captures without knowing which is which.

## The procedure

1. **Capture.** Someone other than the author captures both builds on one machine with the same seed, size and quality. Files carry the scene type in their name, such as `forest.12.png`.
2. **Shuffle.** A script hides which build is which, swaps sides between judges and adds one pair of identical images.
3. **Vote.** At least three fresh agents each judge about ten pairs. For each pair they pick a side or "same", give a confidence and a one-line reason, and say whether a named defect is visible.
4. **Tally.** The script applies a rule fixed in advance.

## The rule

- The new version needs **more than two thirds** of the votes and a majority of the judges.
- "Same" counts against the new version.
- **No scene type may lose.**
- Otherwise the old version stays.
- For bug fixes and speedups, a tie is enough: the change stays if the old version gets under a third of the votes.
- A judge who nearly always picks the same side is dropped. If half the judges were confident about the identical pair, the vote is rerun.

The [judge template](../prompts/judge.md) and the [vote runner template](../prompts/vote-runner.md) let you reproduce this in any engine.

```mermaid
flowchart LR
    O[Old captures] --> S[Shuffle, swap sides, add identical pair]
    N[New captures] --> S
    S --> J1[Judge 1]
    S --> J2[Judge 2]
    S --> J3[Judge 3]
    J1 --> T{More than 2/3 and no scene type lost?}
    J2 --> T
    J3 --> T
    T -- yes --> K[Keep]
    T -- no --> D[Drop and record]
```

## Calibrate the judges

Asked only "which would you rather play?", judges tend to pick the brighter, sharper, higher-contrast image. Over many rounds that [dragged the whole game away from its look](hill-climbing.md#when-winning-rounds-add-up-to-a-worse-game).

The fix was to give each judge reference pictures and a short brief, and to ask which image is closer to that look.

| Brief | Six pairs, an older build against the harsher one |
|---|---|
| "Which would you rather play?" | One judge chose the harsher version 6–0 |
| Reference picture and "Which is closer to this look?" | Two judges chose the softer version 10–2 |

That was a small check, but it changed how every later vote ran.

- Describe the target look and also describe **both** ways to fail. Our brief warns against harsh contrast and against a grey veil.
- Test the question first. It must prefer your references and reject both an over-sharpened and a blurred control.
- For narrow questions, run the plain question too. A question about calm surfaces once passed blurred icons that later lost 0 to 15.
- Match the question to the change. A brief that praised warm light nearly rejected green spells.

## Pitfalls

| Pitfall | What happened | Remedy |
|---|---|---|
| Brightness bias | Brighter images win | Match average brightness |
| Order bias | The second video tended to win | Swap sides between judges |
| Judges disagree | On the same ten screens, three judges gave 0, 7 and 3 votes | Add judges before adding views |
| Invented differences | Judges chose confidently between identical images | Include an identical pair |
| Accidental differences | A moved health bar decided a vote about scenery | Freeze everything except the change |
| Chosen scenes | The author's scenes flatter the change | Let someone else pick seeds |
| Too few scenes | A prototype won 10 of 12 on three scenes, then lost on ten | Confirm on fresh seeds |
| Close-ups | Sharper carvings won 30–0 on crops, against the owner's taste | Decide on whole frames |
| Stills hide motion | A strike lost on stills and won 18–0 as a sequence | Show frame sequences or video |
| Bundles | A combined win twice hid a worse face under better hair | One switch per part |

## Reading the result

Look at the tally per scene type and open the worst loss. A split often shows that the change helps in one place only. [Warm light on points of interest](../tricks/lighting.md#keep-a-trick-only-where-it-wins) shipped for two of four places that way.

A better measurement never overrules a loss on looks. Measurements catch breakage. Votes decide taste, and you overrule the votes.
