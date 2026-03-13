**Base:** The beginning of a *subdivided* edge, closer to its start. These are almost always AND nodes.

**Dependency graph:** A directed graph that represents all the "dependencies" between abilities in a game.

**Entity:** An in-world object in Factorio, excluding tiles, decoratives, and asteroid chunks. Note that asteroid chunks are only separated by the engine for performance reasons, and logically behave mostly like entities. Still, randomizer respects the distinction by the engine, so asteroid chunks are separate node types.

**Graph randomization:** A randomization that changes fundamental game progression. See [here](Graph-randomization-algorithms). Contrasts to *numerical randomization* and *structural randomization*

**Head:** The end of a *subdivided* edge, closer to its end. These are almost always OR nodes.

**Logic:** See *dependency graph*.

**Monotonicity:** The special property of logic, particularly in Factorio, where something that is unlocked stays unlocked. This is violated by some things in the Space Age expansion, such as when traveling to other planets, which is then countered by the [contexts system](Logic-with-contexts).

**Old logic:** The [basic implementation](Simple-logic) of logic that does not involve the [contexts system](Logic-with-contexts).

**New logic:** The more complicated version of logic that involves the [contexts system](Logic-with-contexts). Improves upon [old implementation](Simple-logic).

**Numerical randomization:** A randomization that involves changing a number. Easier to balance, often only requiring some game knowledge to set good limits. Contrasts to *graph randomization* and *structural randomization*.

**Prereq shuffle:** The flagship algorithm for the randomizer. See [here](Prereq-shuffle).

**Randomizer:** Refers to this specific randomizer when not otherwise specified.

**Reflection:** The process of "reflecting" the changes in the *dependency graph* onto the actual game. See [here](Reflection).

**Slot:** A "place" that *travelers* can be matched to; especially in [slot scramble](Slot-scramble).

**Spec:** The list of all randomizations, along with parameters like the settings that turn them on/off.

**Spoof:** Creation of special nodes in the dependency graph that don't relate to real game structure. Not a technical term and often used loosely in any context where extra "fake" nodes are created for logic/randomization purposes.

**Structural randomization:** A randomization that involves changing more than just a number up or down like in *numerical randomization*, but doesn't affect progression like *graph randomization*. For example, changing the offsets of an inserter, or scrambling icons. Currently called "misc randomizations" in the code. Note: these were previously called "misc randomizations," but I am [hoping to change](https://github.com/exfret/propertyrandomizer/issues/17) this.

**Subdivision:** The process/result of splitting all edges of the graph by two additional nodes in the middle of each edge, called the edge's *base* and *head*.

**Traveler:** An "item" that can be randomized to a different place/*slot*; especially in the context of [slot scramble](Slot-scramble).