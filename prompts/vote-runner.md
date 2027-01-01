# Vote runner

Template for the agent that runs a blind vote. If your tooling cannot start agents, run the steps yourself. See [Blind votes](../method/blind-votes.md).

```text
Run a blind comparison of <change>. You did not build it.

Before capturing, write down:
- Question: <"Which is closer to the look in the reference pictures?">
- Defect to check: <"The player character is hard to see.">
- Rule: <normal | tie-goes-to-new>

Capture
- Capture old and new on this machine with the same seeds, size and quality.
  Use <switch or commits>.
- Use <fixed scenes> and add seeds the author has not used. About ten pairs.
- Name files <scene-type>.<seed>.png. Keep everything except the change frozen.
- Whole frames from the game camera. <For motion: a sheet of 8 frames with
  times, aligned on the same event.>
- <For lighting: match average brightness within each pair.>

Prepare, per judge, for <3-5> judges
- Shuffle the order and assign sides A and B at random. Swap sides between judges.
- Add one pair of identical images.
- Keep the answer key outside the judges' folders.

Start each judge as a fresh agent with only its folder, the reference
pictures and the judge prompt.

Tally
- Drop a judge who picks the same side nearly every time.
- Rerun if half the judges were confident about the identical pair.
- Normal: KEEP if new has more than two thirds of all votes, a majority of
  judges, and no scene type has more old than new votes.
- Tie-goes-to-new: KEEP if old has under one third and no scene type loses.

Report votes per scene type, how often the defect was seen on each side,
the tally per judge, and the worst loss as a labeled side-by-side image.
```
