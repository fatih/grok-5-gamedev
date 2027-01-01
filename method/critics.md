# Critics

[Back to the overview](../README.md)

An agent that judges its own work is generous. Each builder therefore hands its result to a separate critic: a fresh agent that gets the rubric, the name of the system and the commands to run the game.

## What the critic does

1. Runs the game and captures its own screenshots. It does not rely on the builder's pictures.
2. Gives one of two verdicts: `CONTINUE` or `WOWED`. The second is reserved for work that holds up next to commercial games.
3. Lists concrete defects with evidence.
4. Ranks the fixes.
5. Changes no code.

In practice nearly every verdict was `CONTINUE`. The value is in the ranked list, which becomes the input for the next round. Use the [critic template](../prompts/critic.md).

## What a useful critique looks like

This is a shortened and generalized version of a real critique of campfire lighting:

```text
Verdict: CONTINUE. The bonfire now leads the frame, but one orange hue
covers the ground and the characters.

Defects (measured over 10 frames)
- Cool pixels fell from 10% to 3% of the frame.
- The hero is lit orange from the front even with the fire behind him.
- Six meters away, the hero is brighter than a figure sitting by the fire.

Fixes, ranked
1. Halve the warm tint on the hero and limit it to the side facing the fire.
2. Reduce the fire's strength and bring back some cool skylight.
3. Shorten the distance over which firelight reaches characters.
```

It names what improved, measures what is wrong and proposes specific changes.

## Make critiques specific

- **Ask about the thing you care about.** General reviews miss weak contact in combat. Ask "does the weapon touch the target?"
- **Ask for timestamps** on defects in video, and check those frames yourself.
- **Say what is intended,** such as hit stop, or the critic will report it as a stutter.
- **List settled decisions** so critics stop reopening them.
- **Have a critic look before you start** when earlier rounds stalled. A fresh critic traced stiff death animations to [how the legs were driven](../tricks/animation.md#loosen-stiff-limbs-in-a-fall).

## Where critics go wrong

**A critic's fix is a guess.** One critic named the round arena floor as the worst weakness in a scene. Replacing it got 1 vote of 30. In one combat round, all three fixes the critic asked for lost their votes. Treat each proposed fix as a hypothesis.

**Critics drift away from your taste.** Critics ranked rejected art above the reference the owner had chosen. An early trailer critic asked to remove the interface, which the owner later required. Before trusting a rubric, check that it ranks work you approved above work you rejected.

**Scores against famous games swing.** At first, critics compared each system with screenshots of commercial games. Our game almost always lost, and the score moved with the choice of reference. That said little about whether today's change helped, so we moved to [blind votes between our own versions](blind-votes.md).

**Critics can be wrong about facts.** Check a surprising complaint in the capture before acting on it.

## When one reviewer is enough

An obvious fix, such as a crash or a missing texture, needs one reviewer. Close calls, rebuilds and anything that changes the look go to a vote. Whatever you chose yourself ships without a vote.
