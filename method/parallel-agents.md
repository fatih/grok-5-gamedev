# Parallel agents

[Back to the overview](../README.md)

One agent built the first prototype. After that, a coordinating agent split the game into systems and gave each system to its own builder. More than 30 agents ended up working in parallel.

```mermaid
flowchart TD
    H[You: short feedback and playtests] --> C[Coordinator]
    C --> A[Lighting agent]
    C --> B[Combat agent]
    C --> D[World agent]
    C --> E[...one agent per system]
    A --> K[Critic and blind judges]
    B --> K
    D --> K
    K --> M[Accepted work goes to main]
    M --> S[Screenshots and playable builds]
    S --> H
```

## Start with a small scaffold

The first agent spent about ten minutes on a scaffold. It split the game into twelve systems, such as world, lighting, characters, combat, effects, audio and interface. The scaffold fixed three things:

- **One folder per system.** An agent edits only its own folder.
- **A small shared interface.** Systems talk through named hooks and events. Each builder published its interface early, so others could use it.
- **Shared commands** to run the game, test one system and capture screenshots.

Twelve builders started right after. Specialists came later, whenever feedback kept returning to one subject: performance, interface art, the map, typography, trailers and onboarding. One integration agent looked after shared code.

Use the [kickoff template](../prompts/kickoff.md) to set this up.

## Shared notes

Agents do not share memory, so they share a folder.

```text
notes/
  scaffold.md            architecture, owners, interfaces, commands
  <system>/notes.md      what changed, known gaps, how to reproduce
  <system>/critique.md   latest verdict and ranked fixes
  requests/<system>.md   inbox for requests from other agents
media/
  <system>/r07-fight.png screenshots, numbered by round
```

Numbering screenshots by round and never deleting old ones turned out to matter. Many comparisons in this repository come from those files.

## Requests between agents

When the effects agent needed something from lighting, it added a line to the lighting inbox: who asks, what is needed and why. Each builder reads its own inbox at the start of every round and marks handled items.

```text
- [open] (effects) Cheap occlusion draws a copy of each fighter on the floor.
  Seen in <screenshot>. Fixed when the copy is gone in that frame.
```

Several fixes in these pages started this way, including [the copied outlines](../tricks/lighting.md#stop-cheap-occlusion-from-copying-outlines) and [the sword and shield stance](../tricks/animation.md#keep-sword-and-shield-apart). Tags such as `(performance)` set priority.

## Keep many agents coherent

- **Write the art direction once** and give it to everyone. Separately built systems otherwise look like different games.
- **Write a one-page brief** before several agents touch the same thing, as for [fight style](../tricks/combat-feel.md#write-one-page-on-fight-style-first).
- **Keep a taste file.** Record what you decided and what the agents learned. It saves you from repeating feedback.
- **Pass on exact words** together with the screenshot. Summaries lose the point.
- **Give shared concerns one owner.** Only one agent changed overall difficulty, and only one system at a time made broad balance changes.
- **Review the combined game.** Each system passed its own tests while the seams between systems broke.

## Land work safely

- Agents commit only their own paths, rebase and push to `main`, and retry when another agent pushed first.
- Unproven features stay behind a switch or on a branch.
- Most visual changes keep a switch back to the old version. That makes [blind votes](blind-votes.md) cheap and made a large rollback possible later.
- A test run checks size and performance budgets per system.
- Each release is pinned to a tested commit.

## Recurring loops

Some work ran on a timer beside the builders.

| Loop | What it did |
|---|---|
| Performance | Four agents cut frame cost. A benchmark ran on real hardware about once an hour. |
| Design checks | Every two hours a reviewer tested three to five checks from established game design practice and filed failures with the owning system. |
| Surfaces | Repeated rounds on over-sharp textures. |
| Balance | A lead, a balance agent and an independent critic tuned the core game with simulated runs. |

## The cost of parallelism

Many agents that each add features will add too many. At one point the first act had about thirty systems. The fix was to switch many extras off behind one shared setting and to tell every agent that ambition now means making the core better. See [How we got here](../how-we-got-here.md).
