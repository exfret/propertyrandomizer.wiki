**Automatability:** The ability to automate something, especially when dealing with *contexts*.

**Base:** The beginning of a *subdivided* edge, closer to its start. These are almost always AND nodes.

**Connector:** A node that is either a *head* or a *base* node in a *subdivision*.

**Context:** A specific way a node can be reached, like in an "*automatable* way in the *room* Nauvis." Nodes can have several contexts if they are reachable in many ways.

**Dependency graph:** A directed graph that represents all the "dependencies" between abilities in a game.

**Emitter:** In the context of *new logic*, a node that sends the same context down its outgoing edges as long as at least one incoming context is satisfied, regardless of what that context is. Usually applies to *room* nodes.

**Entity:** An in-world object in Factorio, excluding tiles, decoratives, and asteroid chunks. Note that asteroid chunks are only separated by the engine for performance reasons, and logically behave mostly like entities. Still, randomizer respects the distinction by the engine, so asteroid chunks are separate node types.

**First pass:** An extra initial stage in a *prereq shuffle* algorithm before the main shuffle for finding a sort that might not work for the original graph, but could still produce a valid prereq shuffle.

**Forgetter:** A node that sends all *contexts* as long as it receives at least one incoming. AND nodes must still have a common context among all incoming edges to be considered as having an incoming context.

**Graph randomization:** A randomization that changes fundamental game progression. See [here](Graph-randomization-algorithms). Contrasts to *numerical randomization* and *structural randomization*

**Head:** The end of a *subdivided* edge, closer to its end. These are almost always OR nodes.

**Isolatability:** The ability to produce something from just materials in a given *room*, without needing deliveries from outside sources. Technologies unlocked from other places are still allowed.

**Logic:** See *dependency graph*.

**Monotonicity:** The special property of logic, particularly in Factorio, where something that is unlocked stays unlocked. This is violated by some things in the Space Age expansion, such as when traveling to other planets, which is then countered by the [contexts system](Logic-with-contexts).

**Multipass:** A descriptor for *prereq shuffle* methods in general that employ a *first pass*.

**New logic:** The more complicated version of logic that involves the [contexts system](Logic-with-contexts). Improves upon the [old implementation](Simple-logic).

**Numerical randomization:** A randomization that involves changing a number. Easier to balance, often only requiring some game knowledge to set good limits. Contrasts to *graph randomization* and *structural randomization*.

**Old logic:** The [basic implementation](Simple-logic) of logic that does not involve the [contexts system](Logic-with-contexts).

**Orand:** Portmanteau of "OR" and "AND". *Orands* are AND nodes created in a one-node *subdivision* of the prereq edges of an OR node. This allows *prereq shuffle* to work on OR nodes by treating each prereq of the OR node as separate AND nodes.

**Pebble:** A node and a context together. Represents a step in progression.

**Prereq shuffle:** The flagship algorithm for the randomizer. See [here](Prereq-shuffle).

**Prototype:** A concept in the Factorio modding API corresponding to the definition of a specific game object. For example, the long-handed inserter entity prototype defines all relevant properties of long-handed inserters, like rotation speeds and so on.

**Randomizer:** Refers to this specific randomizer when not otherwise specified.

**Reflection:** The process of "reflecting" the changes in the *dependency graph* onto the actual game. See [here](Reflection).

**Room:** A place where abilities can be specified to, especially when dealing with *contexts*. Usually, there is one main one for each planet *prototype* and for each space platform *prototype*, with potential subcontexts for *automatability* and *isolatability*.

**Slot:** A "place" that *travelers* can be matched to; especially in [slot scramble](Slot-scramble).

**Spec:** The list of all randomizations, along with parameters like the settings that turn them on/off.

**Spoof:** Creation of special nodes in the dependency graph that don't relate to real game structure. Not a precise term and often used loosely in any context where extra "fake" nodes are created for logic/randomization purposes.

**Structural randomization:** A randomization that involves changing more than just a number up or down like in *numerical randomization*, but doesn't affect progression like *graph randomization*. For example, changing the offsets of an inserter, or scrambling icons. Currently called "misc randomizations" in the code. Note: these were previously called "misc randomizations," but I am [hoping to change](https://github.com/exfret/propertyrandomizer/issues/17) this.

**Subdivision:** The process/result of splitting all edges of the graph by one or two additional nodes in the middle of each edge. One node subdivisions are common in the creation of *orands*. In the case of two nodes, we refer to the additional ones as the edge's *base* and *head*.

**Transmitter:** A node that transmits *contexts*. AND transmitters send on the intersection of their incoming edge's context sets, whereas OR transmitters send on the union.

**Traveler:** An "item" that can be randomized to a different place/*slot*; especially in the context of [slot scramble](Slot-scramble).