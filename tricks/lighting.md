# Lighting

[Back to the overview](../README.md)

Good light in a game seen from above tells the player where to look. Most of these tricks move light to the place that matters and take it away from the rest. Several of them add no light to the scene at all.

Each prompt below is a **template**. It is a general rewrite of the kind of task our lighting agent worked on. Replace the `<placeholders>` with your own scene.

## Gather the light on the fight

**Goal.** When a fight starts, the brightest light in the scene should fall on the fighters.

![Light gathered on a fight in the woods](../media/lighting/gather-wood.jpg)

**Prompt template**

```text
When a fight starts in <area>, move the brightest light onto the fighters.
Fade the existing light shaft out where it stands and fade it in over the
enemies. Dim the ground around the fight and clear the mist in front of each
fighter. Let the fighters pick up some of that light from the same side,
through the fill lights they already have. Add no new lights.
End the effect with the fight. Put it behind a switch and capture the same
frozen frame with the switch off and on.
```

**How it works.** The shaft that normally stands over an arena moves to the enemies' side of the open ground. One broad, soft beam leads and two fainter beams follow, laid out differently in each place. The floor is brightest where the beam lands, except directly behind a body. The other shafts and the ground around the fight get darker.

![The same technique in another clearing](../media/lighting/gather-wood-2.jpg)

**What we learned.** A frozen frame captured twice is the cheapest way to judge light. Nothing moves between the two pictures, so every difference comes from the change.

## Lay pools of light along the road

**Goal.** While the player walks, light should lead the eye along the path.

![Pools of light along a forest road](../media/lighting/road-pools.jpg)

**Prompt template**

```text
Light the roads of <area> while the player walks. Put a pool of key light on
each crossing and at regular steps along each road, where the light can reach
the ground and no fire is close. Join the pools with a fainter strip of light.
Land one shaft in each pool. Let one shaft in view lead, prefer shafts ahead
of the player, and swap them smoothly. Dim the ground off the road.
Remove the loose shafts in the air to pay for the cost. Fade all of this out
when a fight starts.
```

**How it works.** The pools are computed once when the level loads and stored in spare channels of the same light map that fights use. Fights keep their own light unchanged. Beside a fire, the fire lights the road alone.

![A second stretch of the same road](../media/lighting/road-pools-2.jpg)

![Pools of light on another forest road](../media/lighting/road-pools-3.jpg)

![The same layout under moonlight](../media/lighting/road-pools-moon.jpg)

## Soften harsh light a little at a time

**Goal.** Take the hard edges off the walking light and keep its shape.

![Softer light on a forest road](../media/lighting/gentle-road.jpg)

**Prompt template**

```text
The light on the roads of <area> looks too hard. Soften it in two separate
parts, each with its own switch. Light: spread the key light over a few
metres with a longer, even falloff, and keep a minimum of light near the
player. Ground: reduce extra relief lighting and most of the gloss.
Keep the shafts. Try a mild and a strong version.
```

**How it works.** The key light is blurred over a few metres and falls off more evenly. Ground near the player keeps a minimum share of light. The terrain loses its added relief lighting and most of its shine.

**What the judges said.** The strong first version lost, with 15 of 33 votes. It replaced the shafts with one broad column and darkened the foreground. Judges saw less noise but called it hazy, flat and murky. The milder version won 26 of 33. Keeping the same calmer ground during fights then lost, with 9 of 30 votes, so it applies only while walking.

## Stretch moonlight along its direction

**Goal.** Make moonlight look like it comes from one direction across the land.

![Moonlight stretched along its direction](../media/lighting/moon-sweep.jpg)

**Prompt template**

```text
Replace the round pools of moonlight in <area> with long breaks of light
that run along the moon's direction. Give more light to slopes that face the
moon and to crests, and less to hollows. Let one sweep cross each fight.
Hold the average brightness of the frame where it was.
```

**How it works.** The breaks are placed in world space and follow the shape of the terrain. Each existing pool is stretched along the same line, and the floor near the camera stays quieter.

**What the judges said.** It won 26 of 36 votes. Earlier versions with an even, dimmer moon over the whole land were dropped before any vote, because the scene lost its contrast.

## Give each fire one continuous pool

**Goal.** Firelight should start at the flame and spread out from it.

![One continuous pool of firelight](../media/lighting/fire-pool.jpg)

**Prompt template**

```text
In <area>, most of the light a fire puts on the ground is a specular patch
apart from the flame. Keep only a small part of that shine. Make the lamp
brighter with a flatter falloff inside the same range, so no pixel pays for
more lamps. Level off the light where two pools overlap, and hold back the
moonlight a little inside each pool. Near a fire, warm the characters' fill
lights and move them toward the fire's side.
```

**How it works.** Less specular shine and a flatter falloff join the flame and its light into one shape. A warm bounce reaches nearby props. The soft shadow under a character's feet falls away from the fire.

![Firelight in a second fight](../media/lighting/fire-pool-2.jpg)

**What the judges said.** It won 29 of 36 votes at matched brightness. Where several fires overlapped, the full effect brightened the view by 15% and split the judges 10 to 5. Fires in that one place now get about a third of the boost.

## Light a hall through one window

**Goal.** Give an indoor fight one clear source of light.

![A shaft of moonlight through a window](../media/lighting/window-shaft.jpg)

**Prompt template**

```text
In the fights of <hall>, turn the pool of light over the fighters into one
shaft that falls from the side where the windows are. Cut the shape of a tall
window into the light on the floor and hang the same panes in the air.
Shade the hall around it, but spare firelight and some of the back walls.
Remove the other shafts to pay for it. Change the shaft's aim while it is dim.
```

**How it works.** A post-process pass draws the window shape on the floor and three fixed slices of it in the air. Fighters get more fill light, and a baked color grade pulls the hall toward cool stone.

**What the judges said.** A harsher first version split a quick screen 2 to 2. Judges found the hall too dark and the shadow edges grainy. The softer version won 28 of 30 votes.

Two larger halls reuse the same shaft, each with its own color. That version won 29 of 30 votes.

![Late golden light through an arch](../media/lighting/hall-gold.jpg)

![Cold moonlight through broken rafters](../media/lighting/hall-moon.jpg)

## Separate warm light from cool shade

**Goal.** Add depth with color while brightness and contrast stay the same.

![Golden light over slightly violet shade](../media/lighting/gold-over-violet.jpg)

**Prompt template**

```text
Make the light in <area> a little more golden and the shade slightly violet.
Dim the open fields a little. Keep the average brightness and the contrast
of the frame about where they are now.
```

**What the judges said.** It won 30 to 0. An earlier and stronger version had won 33 to 1, but it was set aside when the overall look went back to softer light. See [When winning rounds add up to a worse game](../method/hill-climbing.md#when-winning-rounds-add-up-to-a-worse-game).

## Keep a trick only where it wins

**Goal.** Draw attention to a point of interest with one shared pool of warm light.

![Warm light on a point of interest](../media/lighting/warm-spot.jpg)

**Prompt template**

```text
Put one shared pool of warmer light on the group of props at each
<point of interest>. Vote on each place separately and keep the change only
in the places where it wins.
```

**What the judges said.** It won at two places, 6 to 0 and 5 to 1, and stays there. It lost at two others, 1 to 2 and 2 to 7, where haze flattened the props and the light left the hero.

## Lift only the darkest fighters

**Goal.** Make dark creatures readable without changing the light of the scene.

![Dark creatures lifted out of the shade](../media/lighting/dark-fighters.jpg)

**Prompt template**

```text
Measure the brightness of every fighter in <number> fights and list the
darkest. Find the cause before you add light: switch each light source off
in turn. Then fix it only inside a volume fitted to each dark fighter.
Open the darkest tones and leave bright tones, bright fighters and the
ground alone. Let a group share one budget. Report how much the contrast of
the whole frame moved.
```

**How it works.** A survey of the fighters in about 60 fights found that dark animals were about half as bright as human enemies. The cause was a correction tuned for the ground, which also removed moonlight from bodies. Inside a volume around each dark fighter, part of that light now stays and a little soft light is added.

![The same fix in the woods](../media/lighting/dark-fighters-2.jpg)

**What the judges said.** It won 36 to 0. Of 57 fighters, 12 were too dark before and none after. Contrast over 15 fights rose by 2%. A stronger version that raised contrast by 6% was dropped.

## Stop cheap occlusion from copying outlines

**Goal.** Remove the hard, shifted copy of a cape or leg that cheap ambient occlusion draws on the floor.

![The copied outline beside the fighters is gone](../media/lighting/crease.jpg)

**Prompt template**

```text
Our cheap screen-space occlusion draws a shifted copy of each fighter on the
floor. Near fighters, count only small depth steps as creases. Keep the old
limit everywhere else.
```

**How it works.** The occlusion reads depth at two fixed offsets. Near fighters the largest depth step it counts dropped from 1.2 m to 0.4 m.

**What the judges said.** 14 to 0. Only 1.3% of the pixels changed. The request came from the effects agent, through the [request inbox](../method/parallel-agents.md#requests-between-agents).

## Protect flames and spells from the color grade

**Goal.** A color grade that calms the scenery should leave flames and magic alone.

![Flame cores keep their color](../media/lighting/flame-cores.jpg)

**Prompt template**

```text
The color grade in <area> turns the bright cores of flames grey. Pass the
screen position of the nearest few flames to the grade, and let their bright
pixels keep their light and color. Count the grey pixels in flame cores
before and after.
```

**How it works.** The grade knows where up to eight flames burn on screen. Over six flames, grey pixels in the cores fell from 1,286 to 1. One reviewer approved it as an obvious fix.

The same idea saved green spells in a hall whose grade removed green from damp stone. Clearly green pixels now skip that step, slightly calmed. Without a spell, 0.03% of the pixels change.

**What the judges said.** The first vote used the general lighting brief, which praises warm light, and split 8 to 5. Three new judges were then asked in which picture the spell looks better and reads more clearly. They chose the green 21 to 0.

## Clean up invalid pixels before the glow pass

**Goal.** One broken pixel should never become a white blob on screen.

![A white blob caused by one invalid pixel, and the fix](../media/lighting/invalid-pixel.jpg)

**Prompt template**

```text
A white blob with a black center appears around <object> on some GPUs.
Find the shader math that can produce NaN and fix it. Also add one pass
before the glow pass that replaces any NaN or infinite pixel with the color
of a neighbor and leaves every other pixel alone.
```

**How it works.** Fast math on Apple GPUs can push a value that should stay between 0 and 1 slightly below zero. Raising that value to a power fails. The result is NaN, and the glow pass spreads it. Software rendering on the cloud machines never showed the fault, so the agent built a probe that switched off one suspect at a time on a Mac. One line caused all of it. Invalid pixels fell from 52 in 30 frames to 0.

Afterward the agent checked every power function in the game's shaders. A compute pass also replaces any invalid pixel before the glow, in case a new one appears. Clamp the input of a power function to zero or more, and multiply to square a value.

## Fade lamps in and out

**Goal.** Lamps should not pop on while the player walks.

**Prompt template**

```text
Fade lamps in and out over about half a second when they enter or leave the
set of active lights. Choose lamps for where the view will be a moment from
now, so a fire ahead is lit before it is well inside the frame. Count how
often a lamp in view jumps on or off along two roads.
```

**What the judges said.** On two roads, lamps jumped 11 times before and never after. The vote was 19 to 1, with 16 votes of "same". That is normal for a fix that shows in only some frames, so fixes and speedups pass when the old build gets under a third of the votes. A first version with slower fades made firelight arrive up to half a second late and was dropped.
