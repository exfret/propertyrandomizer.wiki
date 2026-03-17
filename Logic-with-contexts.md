_This page goes over the newest version of logic/the dependency graph in the randomizer. It is recommended that you have read about the [old version](Simple-logic) first, or at the very least have working knowledge about [dependency graphs](Encoding-dependencies). It will also help to read the page on [topological sorting](Sorting)._

# The idea

The Space Age expansion for Factorio makes it so that recipes could be reachable in fundamentally different ways. In the page on [old logic](Simple-logic), we discussed one way to solve this, but really that's just a band-aid. It doesn't address the fundamental issue, which is that the *ways to reach something are different*. It's not that the recipes themselves are different on each planet (which is what having different nodes for each planet *should* represent).

<p align="center">
  <img src="https://i.imgur.com/WvHZUrb.jpeg" width="400">
  <br>
  Having six different nodes for the same recipe just feels wrong to me
</p>

So, we need to address this as a problem with reachability, not with the actual graph construction. In other words, the primary thing to be changed here is the [topological sorting algorithm](Sorting), not the dependency graph. We'll need to modify it so that nodes aren't marked as "reachable" or "unreachable," but rather keep track of the *ways* we can get to them too.

# Introducing contexts

Just so that I have a word for it, I've decided to call the "ways" a node can be reach "contexts." The primary types of contexts are room contexts, which correspond to *where* something can be done. When doing the Kahn topological sort, we include a mapping from nodes to maps which themselves go from these contexts to true/false, showing what contexts a node has. Entries in the queue for the sort algorithm are not just nodes, but also come along with the new context we are adding to that node. This means that a node can appear multiple times in the queue now, as long as it is with a different context (meaning that we're reaching it in a different way).

The fundamental operations are now that AND nodes output the *intersection* of their incoming contexts, and OR nodes output the *union*. For example, if item X is produced by recipes A on Nauvis, B on Gleba, and C on Vulcanus, then item X is reachable on Nauvis, Gleba, *and* Vulcanus. If recipe X requires fluid A, which we can get on Nauvis and on Gleba, and also requires fluid B, which we can get on Nauvis and on Vulcanus, then it can *only* be crafted on Nauvis. It might be helpful to review some [basic set theory](https://plato.stanford.edu/entries/set-theory/basic-set-theory.html) (up to the start of section one should be sufficient) to prime your mind for thinking about contexts.

<p align="center">
  <img src="https://i.imgur.com/CPK4DRL.jpeg" width="400">
  <br>
  AND nodes take on the intersection of their contexts, and OR nodes take the union
</p>

As it turns out, this almost works, except for two special cases. The first is that some nodes should be considered reachable everywhere as soon as they are reachable somewhere. Most importantly, *technologies* are this way (once you unlock a technology, its effects apply everywhere). We call these context *forgetters*. Second are what I call context *emitters*. These always emit the same *one* context no matter what the contexts along their incoming edges are. The only examples of these types of nodes are those representing the rooms (planets and the space platform). No matter how you reach these nodes, once you're there, you're within their context. In other words, no matter how you've reached Vulcanus (probably from the space platform), everything reached after Vulcanus is now within the context of Vulcanus (rather than the space platform). Thus, nodes are all of one of these three types:

1. **Transmitter:** Sends *union* of incoming contexts if an OR node, or *intersection if an AND node
2. **Forgetter:** Always sends *all* contexts, if it receives any
3. **Emitter:** Always sends a specific context, if it receives any

Once these special cases are accounted for, things just magically work out! Indeed, the vast majority of Factorio reachability logic functions with this simple intersection/union trick.

# An example

Let's imagine we run the extended sorting algorithm on the following portion of the dependency graph.

<p align="center">
  <img src="https://i.imgur.com/drs4ZtN.jpeg" width="500">
  <br>
  The room nodes will emit their corresponding contexts once reached; other nodes follow the normal union/intersection rules
</p>

The starting location node is a special AND node with no prerequisites to allow Nauvis to be reachable from the start. Since it is a normal/transmitter node, this also implies due to [vacuous truth](https://en.wikipedia.org/wiki/Vacuous_truth) that it sends all contexts along the edge to Nauvis. However, Nauvis is an emitter and thus ignores its incoming contexts, choosing to instead send just the Nauvis context, which propagates through the graph as shown in the example queue for a Kahn sort below.

<p align="center">
  <img src="https://i.imgur.com/D7PQ0Qk.jpeg" width="700">
  <br>
  In reality, the queue would only save the new outgoing contexts, not the incoming contexts that triggered them
</p>

Note that Gleba does not start emitting its context until it's received at least one context, so the stone entity node does not yet receive the Gleba context. This restriction is because you can't get stone on Gleba without getting to Gleba in the first place. The same applies to technologies. They always send all contexts to their outgoing edges as long as their prerequisites are met. In the case of technologies, which are AND nodes, this means that at least one context is shared among all prerequisite edges. Thus, when coloring the edges by the contexts they carry, the graph might look now like this:

<p align="center">
  <img src="https://i.imgur.com/9RUp3GX.jpeg" width="500">
  <br>
  Dashed edges mean no context(s) are being sent along that edge yet; pink means all contexts (just so I don't have to draw every color)
</p>

Then, say we discover Gleba. It's probably through dropping down from a space platform, meaning the incoming edge will have the space platform context, but that doesn't matter since the Gleba room node sends out the Gleba context regardless. This might then cause the graph to look like this:

<p align="center">
  <img src="https://i.imgur.com/HzLPQSO.jpeg" width="500">
  <br>
  The stone entity/mine nodes are now reprocessed with the new contexts
</p>

This could result in the following queue. In reality, we wouldn't be saving the incoming contexts in the program, and we'd only save the *new* outgoing contexts (so in this case just Gleba, Gleba, Gleba) in the queue. There would be a separate variable in the program for finding all outgoing contexts that we've processed so far for a node. To help read the last step in the queue, this corresponds to an AND node and is thus the intersection of (the incoming edge carrying all contexts) with (the incoming edge carrying Nauvis and Gleba contexts), which gives (edges carrying Nauvis and Gleba contexts). Since only the Gleba context is new, we would just end up adding and processing that in the queue in the actual program.

<p align="center">
  <img src="https://i.imgur.com/iChVkFL.jpeg" width="700">
  <br>
  The stone entity/mine nodes are now reprocessed with the new contexts
</p>

# Automatability and isolatability

The context system can also be extended to determine other "ways in which something is reachable." For example, we can split each room context into four further subcontexts for whether something is reachable in an isolated and automatable manner, in an isolated manner, in an automated manner, or in a way that might not be isolated or automatable. Here, "isolated" means "without needing deliveries from other planets. This is important for testing things like the ability to build a rocket silo from just the stuff on a planet. Our contexts can be expressed set theoretically as the following, where the fancy P is the power set operator (set of all subsets of a set).

<p align="center">
  <img src="https://i.imgur.com/dFbjXub.jpegg" width="700">
  <br>
  You don't need to actual understand this math-y bit but as a math student I felt I needed to put it in here :)
</p>

One possible context is `(Vulcanus, {isolatability})`. If a node has this context, it is *at least* reachable on Vulcanus in an isolatable manner (i.e.- without shipments from other planets), though could also be reachable in other manners. Note that this context already *implies* the context `(Vulcanus, {})` (that is, reachable in a way that isn't necessarily automatable or isolatable), showing that contexts now aren't just strictly distinct. Also note that having both the context `(Vulcanus, {isolatability})` and `(Vulcanus, {automatability})` does not imply having the context `(Vulcanus, {automatability,isolatability})`, since there could be a way to get the thing in an isolatable manner, and a way to get it automatab-ly, but not at the same time!

In logic, there are some edges that can now add the automatability context, and some that can remove it. The same holds for isolatability. For example, the edge connected `entity-mine` to `item` is given the automatability context if that entity is a resource and it can be mined by something other than the character (thus, the mining can be made automatic). By "given the context," we actually mean that every context successfully transmitted through that node gets all subcontexts upgraded to include the automatability context as well. So if previously we just had the context `(Nauvis, {})`, we would get the context `(Nauvis, {automatability})` afterward.

# Drawbacks

This system, especially the last part, is hard to explain and heavily conceptual. This is the primary drawback, since it may decrease the ease of contribution by others. Still, much of the logic can be handled without even touching the contexts system, and I firmly believe it is at least the "right" way to think of things. Though, I'm still debating if the 20+ hours to switch logic completely, along with the now-split system, was worth the effort.

# Next steps

We're almost ready for the pinnacle of the randomization effort, [multipass methods](Multipass-methods)! Make sure to read about the [slot scramble algorithm](Slot-scramble) first.