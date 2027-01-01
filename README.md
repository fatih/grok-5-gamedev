# Making games with Grok 5

[Grok 5](https://spacexsi.com/news/grok-5) was just released. Here are lessons, workflows and prompt templates for building a game with many Grok 5 agents working in parallel.

![A knight crosses a stone bridge between warm firelight and blue mist](media/hero.jpg)

These lessons come from [**Ultora**](https://x.com/fatih/status/2138746436816666768), a dark fantasy deckbuilder made in Godot with Grok 5. It is inspired by Diablo 2 and Slay the Spire: you explore a dark world and fight with cards.

There was no single prompt behind it. More than 30 agents worked at the same time, each on one part of the game, while I steered with short messages and played new builds. This repository collects what worked, what failed, and prompts you can adapt to your own game.

Much of this is an artistic choice, and I know it's highly subjective. Your taste or your own idea might be better than mine. Agents will do their best with what you give them, but they don't know what you like until you tell them. So it's important to keep steering them, and to stop them when they go the wrong way. Taste is a very personal thing, and steering well takes some of your own. I think reading books, listening to classical music, knowing a bit about typography and things like that all help.

## Try the demo

I put together a short, free demo of Ultora that showcases some of the game's mechanics and visuals. You follow one road and fight three card battles, which takes a few minutes. The game is still a work in progress.

| Platform | Download | You need |
|---|---|---|
| macOS | [Download for macOS](https://github.com/fatih/grok-5-gamedev/releases/download/v0.1.1/ultora-demo-v0.1.1-macos.dmg) | A Mac with Apple silicon |
| Windows | [Download for Windows](https://github.com/fatih/grok-5-gamedev/releases/download/v0.1.1/ultora-demo-v0.1.1-windows.zip) | 64-bit Windows 10 or 11 |
| Linux | [Download for Linux](https://github.com/fatih/grok-5-gamedev/releases/download/v0.1.1/ultora-demo-v0.1.1-linux.tar.gz) | 64-bit Linux (x86_64) |

The builds aren't signed by a registered developer, so macOS and Windows may warn you the first time. The [release page](https://github.com/fatih/grok-5-gamedev/releases/tag/v0.1.1) explains how to open the demo and lists the controls.

## Start here

| If you want to | Read |
|---|---|
| Run many agents on one game | [Parallel agents](method/parallel-agents.md) |
| Improve quality in steady steps | [Hill climbing](method/hill-climbing.md) |
| Get honest reviews of agent work | [Critics](method/critics.md) |
| Decide whether a change is better | [Blind votes](method/blind-votes.md) |
| Copy a prompt and go | [Prompt templates](prompts/README.md) |
| See how the project unfolded | [How we got here](how-we-got-here.md) |

## The loop in brief

1. Split the game into systems. Give each agent one folder.
2. Work in rounds of 30 to 90 minutes, with one goal per round.
3. Put every change behind a switch and capture the same frame with it off and on.
4. Let a separate critic and a blind vote decide. Keep only clear wins.
5. Every few rounds, compare against where you started, and play the game yourself.

## Tricks

Each trick has a goal, a prompt template, a short explanation, a before and after, and what the judges said.

<table>
<tr>
<td width="50%"><a href="tricks/lighting.md"><img src="media/thumbs/lighting.jpg" alt="Golden light in a stone hall"></a><br><a href="tricks/lighting.md"><b>Lighting</b></a><br>Gather light on the action, lead the eye along roads, give each fire one pool.</td>
<td width="50%"><a href="tricks/soft-look.md"><img src="media/thumbs/soft-look.jpg" alt="A calm forest clearing"></a><br><a href="tricks/soft-look.md"><b>A soft, painted look</b></a><br>Remove crunchy textures and keep detail where it matters.</td>
</tr>
<tr>
<td><a href="tricks/world.md"><img src="media/thumbs/world.jpg" alt="A small stone house with props"></a><br><a href="tricks/world.md"><b>World building</b></a><br>Landmarks and props composed for a fixed camera.</td>
<td><a href="tricks/effects.md"><img src="media/thumbs/effects.jpg" alt="Ice spikes around an enemy"></a><br><a href="tricks/effects.md"><b>Visual effects</b></a><br>Strong hits, fire and ice that keep fighters visible.</td>
</tr>
<tr>
<td><a href="tricks/combat-feel.md"><img src="media/thumbs/combat.jpg" alt="A knight takes a hit"></a><br><a href="tricks/combat-feel.md"><b>Combat feel</b></a><br>Hit stop, knockback, staging and pacing.</td>
<td><a href="tricks/animation.md"><img src="media/thumbs/animation.jpg" alt="A knight in a ready stance"></a><br><a href="tricks/animation.md"><b>Animation</b></a><br>Poses and motion that read from a distant camera.</td>
</tr>
<tr>
<td><a href="tricks/performance.md"><img src="media/thumbs/performance.jpg" alt="A camp around a bonfire"></a><br><a href="tricks/performance.md"><b>Performance</b></a><br>From 12 fps to a steady 60.</td>
<td><a href="method/hill-climbing.md"><img src="media/thumbs/drift.jpg" alt="Firelit ruins in blue mist"></a><br><a href="method/hill-climbing.md#when-winning-rounds-add-up-to-a-worse-game"><b>When winning goes wrong</b></a><br>How a night of approved changes made the game worse, and how we caught it.</td>
</tr>
</table>

## A few examples

**Calm the ground under the fight.** Local contrast fell 41% and judges chose it 14 to 1. [More](tricks/soft-look.md#calm-the-ground-under-the-fighters)

![Harsh paving compared with calm ground](media/soft-look/calm-ground.jpg)

**Light an indoor fight through one window.** Across two halls it won 29 of 30 votes. [More](tricks/lighting.md#light-a-hall-through-one-window)

![A dim hall compared with a hall lit by a golden shaft](media/lighting/hall-gold.jpg)

**Grow and shatter ice around an enemy.** Won 44 to 0. [More](tricks/effects.md#grow-and-break-ice-around-a-body)

![Ice effect before and after](media/effects/ice.gif)

**Build landmarks at the size the camera shows.** Two rebuilt landmarks won 33 to 0. [More](tricks/world.md#build-landmarks-at-the-size-the-camera-shows)

![A shrunken gate compared with a gate built for the camera](media/world/low-gate.jpg)

## Five things worth knowing first

- **Judges prefer brighter and sharper.** Without a reference picture, many rounds of votes drift toward harsh contrast. [How to calibrate them](method/blind-votes.md#calibrate-the-judges)
- **A critic's suggestion is a guess.** Test it. One fix for a critic's top complaint won 1 vote out of 30.
- **Split bundles.** When a change loses overall, some of its parts often won.
- **Passing tests say nothing about speed or fun.** The first build passed every test at 12 fps.
- **Parallel agents add features.** Tell them to spend their effort on quality.

## About this repository

- All prompts are **templates**. They were rewritten in general form from the tasks our agents ran. Replace the `<placeholders>`.
- Votes come from blind comparisons by groups of agents, run during development. Treat them as evidence from one game.
- Pictures are from development builds of Ultora, which is still in progress. Some are cropped.
- This repository holds no game source code or reusable assets. The [demo](#try-the-demo) is a playable build with its own terms.

## License

Text and prompt templates are licensed under [CC BY 4.0](LICENSE). Screenshots, images and animations are © Fatih Arslan, all rights reserved. See [LICENSE](LICENSE).
