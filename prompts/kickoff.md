# Kickoff

Template for the coordinating agent. See [Parallel agents](../method/parallel-agents.md).

```text
We are making <game> in <engine>. <Two or three sentences on what the player
does and how it should feel.>

Scope: <the smallest complete slice, such as the first level>.
Target: steady <60> fps on <hardware>.
Art direction: <style, palette, references>. Avoid <what you do not want>.
Reference pictures of the look I want: <files>.

1. Start one agent to build a minimal scaffold, in about 15 minutes:
   - one folder per system: <world, lighting, characters, combat, ui, audio>
   - a small shared interface of hooks and events between systems
   - commands to run the game, test one system, and capture fixed scenes
     from a given seed
   - notes/scaffold.md describing all of the above.

2. Then start one builder per system in parallel. Each builder:
   - edits only its own folder
   - publishes its interface early
   - works in rounds of 30 to 90 minutes and improves one thing per round
   - keeps notes in notes/<system>/notes.md
   - asks other systems for changes in notes/requests/<system>.md
   - puts each change behind a switch and gets it reviewed by a separate
     critic or a blind vote before merging
   - saves screenshots as media/<system>/r<NN>-<view>.png.

3. Start one integration agent for shared code, and have it review the
   combined game regularly.

4. Keep TASTE.md with my decisions. Pass my feedback to builders in my own
   words, with the screenshot.

5. Send me a few new screenshots every <30> minutes and a playable build at
   each milestone.

Rules: <for example, no AI-generated images>. Prefer improving the core
over adding features. Do not stop rounds unless I ask.
```
