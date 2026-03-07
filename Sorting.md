# What is a topological sort?

In the context of the randomizer, topological sorting, or just "sorting," refers to the process of putting nodes in a _completion order_. That is, it is a list of nodes so that each node's ability can be completed in order without requiring future nodes. Here is an example of a simplified dependency graph and a possible topological sorting of that graph.

<p align="center">
  <img src="https://i.imgur.com/iSNdWaB.jpeg" width="400">
  <br>
  OR nodes are in orange and AND nodes are in blue
</p>

<p align="center">
  <img src="https://i.imgur.com/CI7AJZ6.jpeg" width="800">
  <br>
  A possible (topological) ordering of the nodes in the last graph
</p>

Note that "Mine X" was an AND node with no incoming dependencies/prerequisites. These are _source nodes_, meaning they can always be immediately chosen in a topological sort. This is because an AND node is reachable if "all" its prerequisites are satisfied, so in particular with no prereqs, the AND node is already reachable! This is called "vacuous truth" and indeed appears in Factorio too: a recipe with no ingredients can always be crafted. Conversely, an OR node with no incoming edges is _never_ satisfiable.

# Kahn sort

We want to perform topological sorts efficiently, because we do them several times during randomization and the full dependency graph for Factorio is on the order of tens of thousands of nodes. Luckily, there is an efficient way using an adaptation of [Kahn sort](https://en.wikipedia.org/wiki/Topological_sorting#Kahn's_algorithm) to work with OR nodes as well.

The main idea is to keep a queue, which will at the end hold all nodes in a topologically sorted order. At any given step, we are processing one of the nodes in the queue. The queue starts populated with the source nodes (AND's with indegree/number of incoming edges equal to zero). To process a node, we visit each of its _dependents_ (the nodes connected to its _outgoing_ edges) and check if it was just satisfied. For OR nodes, this means that this was the first time it was visited, and for AND nodes, this means that it has finally been visited by all its prereqs. If any dependent is satisfied and wasn't already previously added to the queue, it is added. After visiting all dependents, we move on to process the next node in the queue. This repeats until we get to the end of the queue.

# An example

Let's say we start with the dependency graph from before. At each stage, we'll show what nodes we've visited in the graph along with the current state of `Q`. The first step in Kahn sort adds the two source nodes to the queue `Q`. The order in which the sources are added is arbitrary and doesn't matter. At this point, we haven't processed any nodes yet, so we just have the same graph as before.

<p align="center">
  <img src="https://i.imgur.com/iSNdWaB.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/PStLWDR.jpeg" width="800">
  <br>
  Let's just say "Mine X" comes first this time
</p>

We now process the node for our current position in the queue, which is "Mine X." To do this, we consider its dependents and whether each of them are now satisfied. There is only one dependent, "Item X," and since it's an OR node that wasn't previously satisfied, it now becomes satisfied and is added to `Q`.

<p align="center">
  <img src="https://i.imgur.com/DXl3CTk.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/6wkNDsm.jpeg" width="800">
  <br>
  As "Item X" was newly satisfied, it's added to the queue
</p>

Next, with the pointer moved forward we now point at "Mine Y," which we process in a similar fashion.

<p align="center">
  <img src="https://i.imgur.com/2fxJZb3.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/sE6Ksxs.jpeg" width="800">
  <br>
  Note that Item Y still has another prerequisite, but as an OR node it only needed one incoming edge satisfied
</p>

The following step is slightly more exciting: we consider the lone dependent of "Item X," which is "Recipe Z," but this isn't satisfiable yet. This is an AND node, so _both_ prereqs need to be satisfied, and we haven't visited "Item Y" yet.

<p align="center">
  <img src="https://i.imgur.com/ktTpaR9.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/8OdWH1Y.jpeg" width="800">
  <br>
  If only recipes were OR nodes, then we could have added "Recipe Z" to the queue...
</p>

However, there is no need to fret, because processing "Item Y" triggers a check on "Recipe Z" again, where we find that _now_ both prereqs are reachable, so we add "Recipe Z" to `Q`.

<p align="center">
  <img src="https://i.imgur.com/SkbnxW2.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/9EQ4QcW.jpeg" width="800">
  <br>
  "Recipe Z" is reachable!
</p>

Another interesting thing happens when processing the newly added "Recipe Z." It has _two_ dependents, but the "Item Y" dependent was already satisfied, so we don't add it again to `Q`. (A node is only added if it is now reachable _and_ it wasn't already put in `Q`).

<p align="center">
  <img src="https://i.imgur.com/P1mBPdu.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/85741Cf.jpeg" width="800">
  <br>
  Almost there!
</p>

Finally, when we process "Item Z," we find no dependents, so nothing is added to `Q`. This is not enough on its own for us to stop, but we _also_ don't have anything else further down in the queue, so we return `Q` and are done.

<p align="center">
  <img src="https://i.imgur.com/0v87aQK.jpeg" width="400">
</p>

<p align="center">
  <img src="https://i.imgur.com/Lz5BFDO.jpeg" width="800">
  <br>
  We did it!
</p>

# Blacklists and caching

_This part is a bit abstract and will make more sense once you read about the [prereq shuffle](Prereq-shuffle) algorithm, but it's good to plant these thought seeds in your head now._

One use of topological sorting is to figure out what is reachable with the things we've randomized so far. The basic idea is to then choose new prerequisites from things that are reachable without using nodes whose prerequisites we haven't committed to yet. That is, we need to solve the problem of topological sorting without using some subset of nodes. This is fairly simple, as we just don't include those nodes in the queue when performing Kahn sort, but does add some code bloat.

The tricky part is that we need to do this _at each step of the randomization process_. That is, whenever we are randomizing the prerequisites for the next thing, we want to compute what is reachable, but with a slightly less restrictive blacklist. In other words, we are going to run topological sort with a blacklist again and again, iteratively removing things from the blacklist.

Instead of running the full algorithm each time, we instead cache the results (mainly the queue, but also auxiliary data as needed) from the last sort and only update locally from the node that we just removed from the blacklist. That is, we add this node to the queue and continue Kahn sort as normal until we run out of nodes again. When we return, we also pass back the updated queue/auxiliary data.

# Implementation

For more implementation details, see the relevant code files.

There is also simplified python code (may not be up to date) located in the `docs/algorithms` python module included with the randomizer. This python code is purely for pedagogical use in understanding the algorithms and is not used in the mod.

# Variants and extensions (optional)

It's possible to replace the queue with a stack, or take out nodes in a random order for different sort structures (a stack will be more depth-first whereas a queue will be more breadth-first). The latter, a random ordering, is beneficial to reduce determinism and allow the randomization process to depend more on the seed. The order in which sources and dependents are added to the queue is also a place for customization.

Also, sorting can be extended to decide not just boolean reachability, but reachability with extra "context" with regards to _how_ it is reachable. For example, we can find out if an item is reachable in an automatable way on Vulcanus, or can be made directly from Gleba materials without needing shipments from other planets. This is, like, a whole thing, so it's covered on [its own page](Logic-with-contexts).

# Next steps

You are now prepared to read through most of the algorithms listed on the main [graph algorithms page](Graph-randomization-algorithms). I recommend you start with [prereq shuffle](Prereq-shuffle), which is the flagship algorithm of the randomizer and also among the simplest to understand.