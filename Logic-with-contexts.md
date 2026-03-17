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

As it turns out, this almost works, except for two special cases. The first is that some nodes should be considered reachable everywhere as soon as they are reachable somewhere. Most importantly, *technologies* are this way (once you unlock a technology, its effects apply everywhere). We call these context *forgetters*. Second are what I call context *emitters*. These always emit the same *one* context no matter what the contexts along their incoming edges are. The only examples of these types of nodes are those representing the rooms (planets and the space platform). No matter how you reach these nodes, once you're there, you're within their context. In other words, no matter how you've reached Vulcanus (probably from the space platform), everything reached after Vulcanus is now within the context of Vulcanus (rather than the space platform).

TODO: Image showcasing three node types!

Once these special cases are accounted for, things just magically work out! Indeed, the vast majority of Factorio reachability logic functions with this simple intersection/union trick.

# An example

TODO: A Kahn-sort like example but with the contexts system?

# Automatability and isolatability

TODO: Discuss extended contexts

# Drawbacks

TODO: Discuss "maybe this was overkill"