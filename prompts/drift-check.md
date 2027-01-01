# Drift check

Template for comparing many rounds of work with where they started. See [When winning rounds add up to a worse game](../method/hill-climbing.md#when-winning-rounds-add-up-to-a-worse-game).

```text
Compare the current build with <starting build or approved build>.

- Capture the same <6-10> scenes in both, with the same seeds and settings.
- Measure brightness, contrast, local contrast, edge sharpness, share of
  near-black pixels, frame time, and time the player spends waiting.
- Put each pair side by side with labels.
- If something drifted, group the changes made since then and switch off one
  group at a time. Report how much of the drift each group explains.
- Propose a test that records the approved values and fails on one large
  change or on several small changes in the same direction.

Change nothing in the game until I have seen the comparison.
```
