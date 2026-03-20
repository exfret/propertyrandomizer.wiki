# The what

A game randomizer is a mod that changes something about the game in a random/procedural way. This mod in particular changes assembling machine crafting speeds, so maybe you get slower or faster ones; inserter offsets, so maybe they pick up or drop off items from different spots; and even whole progression structures like every recipe's ingredients, so that maybe utility science packs require atomic bombs. These three examples demonstrate three categories of randomization:

1. Numerical randomization, which just changes a number up or down
2. Structural randomization, which changes some structure of the game like the inserter offsets, but doesn't affect core game progression
3. Graph randomization, which changes the core structure of progression, leading to potential sequence breaks where things that would normally be unlocked late are unlocked much earlier

This wiki is primarily devoted to the third point. That is because the graph randomizations are the most conceptual, and additionally best satisfy my goals. So what are they, and why would someone play a randomizer?

# The goals

Primarily, randomizers create fresh player experiences without the need for a meticulously crafted new overhaul. They trade some level of balance for a wider range of possibilities. Additionally, many people find their wackiness charming and funny. Personally, I am drawn to them for the challenge of designing algorithms that satisfy the constraints I want my randomizer to follow. This wiki goes into depth about the solutions I have come up with to randomize the fundamental progression of Factorio itself, while keeping the game (mostly) balanced and playable. Primarily, my goals for the randomizer at the end of the day are the following, roughly from highest priority to lowest:

1. **Completability:** The game should be able to be completed (i.e.- no softlocks). This includes "softer" softlocks in the sense that one could technically progress, but doing so would be unduly painful for the player (e.g.- needing to manually mine ores for an hour to unlock mining drills).

2. **Wackiness:** The experience from the randomizer should be fresh, and present new and interesting challenges. We know we've succeeded on this if players end their run saying things like "Wow, it's like I was playing the game for the first time again!"

3. **Preservation:** While every individual "piece" of the game is randomized, the actual content should be preserved. My randomizer does not use procedural content generation. Rather, I really wanted to show off what can be done by simply using what's already there.

4. **Balance:** Disregarding unduly painful experiences, it's not too important, but things should still be generally balanced so that one aspect/early powerful unlock doesn't dominate the run. This supports that the new decisions presented by the randomizer are interesting and nontrivial.

# Preventing softlocks

As mentioned above, the primary goal is to not include softlocks. This turns out to be an interesting algorithmic problem. I'm not just interested in the randomizer for the end result, actually. Rather, the theoretical aspects of working around the various constraints for the game being balanced, wacky, etc. while keeping the game completable is a riveting problem. Coming from a math background, I have truly been nerd-sniped by this project.

To learn more about the ways I've come up with for tackling these issues (and the issues themselves, you can start at the page overviewing [graph randomization algorithms](Graph-randomization-algorithms).

# Helping out

Regardless of your background, part of the purpose in creating this wiki (which has taken many hours) is to encourage others to perhaps join me on this task. I really do think randomizers present interesting problems to consider, so I hope you'll find it interesting enough to contribute code or ideas. See the page on [contributing](Contributing) for more information.