# How we got here

[Back to the overview](README.md)

Ultora went from a first message to the build in these pictures in under three days. This page is about how the work changed along the way. The game is still in development.

## 1. One agent, one prototype

It started with a question about why certain card games are fun, followed by a request for a prototype: a dark fantasy game in the spirit of Diablo 2, with card combat like Slay the Spire, built in Godot. One act only, then iterate.

The first prototype was small: simple 3D shapes with real-time lights and shadows.

## 2. Twelve agents in parallel

The next morning the project moved to a coordinator with many agents. One agent wrote a scaffold in about ten minutes, and twelve builders started at once, each with its own critic. See [Parallel agents](method/parallel-agents.md).

Within the first hour came the first hard rule. Some early screenshots used generated images, and they looked cheap. **AI image generation was banned**, and everything made that way was removed. From then on, agents made art in Blender and with code.

## 3. The first playable build ran at 12 fps

By early afternoon there was a numbered Mac build. All tests passed, and the game ran at about 12 frames per second.

![An early fight, with a large white flash over the target](media/history/early-fight.jpg)

*A crop from an early fight on the first day.*

That build led to dedicated [performance](tricks/performance.md) agents with a target of 60 fps. The same conversation set the direction for feel: fast and fluid, with no chase after realism.

## 4. Steering by reaction

For the rest of the first day, screenshots arrived about every 30 minutes and feedback went back within minutes. Most messages were reactions to something on screen.

| What was on screen | Direction given |
|---|---|
| Large effects and banners in fights | Lighter fights, same dark style |
| The same road every run | A new map each run |
| An ornate interface frame | Restrained, with small refined touches |
| A flat diagram as the route map | A painted, living map |
| An interface that followed a reference too closely | Its own layout |
| A proposal to grow to three acts | Perfect the first act |

Agents sometimes overshot. Told not to copy a reference, they removed the health globe the owner wanted to keep. The lesson went into the shared notes: change the thing named and keep the rest.

Specialists were added as topics came up. By night there were agents for design, interface art, the map, typography and trailers.

## 5. Simplicity

On the second morning the feedback shifted from how the game looked to how it played. Too many mechanics arrived at once, under invented names. The agents cut the opening down, introduced mechanics gradually and renamed terms in everyday words. A recurring loop also started on [calmer surfaces](tricks/soft-look.md).

That evening the owner asked for the core game to come first. Agents had added about thirty systems. Many extras were switched off behind one setting, and a small team of agents began tuning the core with simulated runs.

## 6. From scores to blind votes

Early critics scored the game against commercial titles. It nearly always lost, which gave little guidance. A shared judging guide replaced that with [blind votes](method/blind-votes.md) between the old and new version, and by the second evening it governed the work.

## 7. A night of winning the wrong thing

With the vote in place, agents ran through the night. They produced many of the improvements in these pages. They also pushed contrast and sharpness up step by step, and each step won its vote.

The next build looked harsh and felt slower. The owner picked earlier screenshots as the target, and the agents restored that lighting and ground. [Hill climbing](method/hill-climbing.md#when-winning-rounds-add-up-to-a-worse-game) covers what went wrong and the safeguards added after.

## 8. Now

Judges now compare against reference pictures of the chosen look, and a test fails when contrast drifts. Work continues in the same short rounds.

![The camp today](media/gallery/camp.jpg)

![A forest path today](media/gallery/wood.jpg)

## What I would tell you before you start

- Play the game yourself early. Tests passed at 12 fps.
- Expect to steer. There is no magic prompt.
- Give agents a picture of what you want. Adjectives drift.
- Keep old builds and old screenshots. You will want to compare.
- Put every change behind a switch.
- Spend parallel agents on quality. Left alone, they add features.
- Write your decisions down where every agent reads them.
