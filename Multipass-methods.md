_This page builds on the [prereq shuffle](Prereq-shuffle) algorithm, so you should probably read that first. Additionally, some parts will assume an understanding of [new logic](Logic-with-contexts) and/or [slot scramble](Slot-scramble)._

# A breakthrough

Recall that in [prereq shuffle](Prereq-shuffle), the primary issue is that the progression from vanilla is overly preserved by the algorithm. If node X requires node Y, then it will never be placed afterward. This prevents fun things like construction bots before blue science, or railgun ore on nauvis. One approach could be to design and use a new algorithm that can switch around things more, like [slot scramble](Slot-scramble). However, a key idea might allow us to have the stability and flexibility of prereq shuffle while allowing progression jumps at the same time. Let's start by analyzing *why* prereq shuffle cannot reorder nodes that require each other. Take the following dependency graph, for example.

<p align="center">
  <img src="https://i.imgur.com/NrYGP13.jpeg" width="600">
  <br>
  Let's just analyze this snippet
</p>

Say we're randomizing recipe ingredients, so the edges from items to recipes are all going to be randomized. The reason prereq shuffle can't, for example, make pumpjacks the ingredient to steel plates is because any sorting of the above graph puts steel first, and we don't allow backward edges as prereq shuffle must respect our sort.

<p align="center">
  <img src="https://i.imgur.com/VSthT7c.jpeg" width="600">
  <br>
  Backward edges are not allowed
</p>

But the key observation by contributor Nifyr is that we *don't* have to respect a sort with regards to the original graph. As long as prereq shuffle *could* succeed on a sort (ideally fairly often as well), that sort is fine to use. It doesn't have to be a sort that is valid with respect to the vanilla dependency graph. For example, since we're randomizing recipe ingredients anyways, it's possible that we make pumpjacks require iron gear wheels instead of steel plates, maybe, and then it's perfectly fine for steel plates to require smelting pumpjacks. So the following sort could also be a valid one to use for prereq shuffle.

<p align="center">
  <img src="https://i.imgur.com/kTKEwqU.jpeg" width="600">
  <br>
  With respect to this sort, we could have steel plates require pumpjacks as an ingredient
</p>

Since we're still respecting *some* sort with prereq shuffle, we still guarantee no softlocks. The issue then becomes finding a sort that will work. Note that there are still constraints depending on what we are randomizing. For example, if we don't randomize what building steel plates are made in, we still must have furnaces come before steel plates so that they can be smelted. So essentially, *we're sorting with respect to the randomized edges removed*. So, we only *really* need to respect the edges in this graph, not the above one.

<p align="center">
  <img src="https://i.imgur.com/pUnpZez.jpeg" width="600">
  <br>
  Notice that the randomized edges from items to recipes don't have to be respected
</p>

There is an issue, in that there are more constraints than are encoded in the graph. For example, we still want to preserve costs, so pumpjacks for example shouldn't be 1000x more expensive. There are a decent number of these balancing constraints. Respecting the original graph often gives sortings that make these balancing constraints easier to satisfy, so that we don't run out of valid prerequisites for our dependents, causing a failure in the prereq shuffle step. Thus, finding a valid "first pass sort" could be complex, whereas the prereq shuffle step is usually fairly easy in comparison. It may even be advantageous to take some of those original randomized connections in mind. In general, though, this isn't necessary.

<p align="center">
  <img src="https://i.imgur.com/MVcFeIU.jpeg" width="600">
  <br>
  We can divide the graph into green dashed ones are randomized edges (can be ignored) and the red solid fixed ones (must still be respected)
</p>

Looking at the above graph, then, we see that no matter what sort we use, we still *must* put steel plates after furnaces, so furnaces can't require steel plates.

<p align="center">
  <img src="https://i.imgur.com/4TNuHM2.png" width="300">
  <br>
  Furnaces requiring steel plates still creates a "loop"
</p>

However, since the edge from steel plates to pumpjacks is now broken, steel plates in pumpjacks is allowed with just recipe ingredient randomization.

<p align="center">
  <img src="https://i.imgur.com/L1ijnrh.png" width="300">
  <br>
  Steel requiring pumpjacks does not create a loop anymore
</p>

Once we similarly break edges for crafting category (like not necessarily needing furnaces for steel plates) and tech unlocks (not necessarily even needing the steel plates to be unlocked by a technology), we see steel plates become a sort of free-floating node that could theoretically go anywhere in the graph. We have a similar situation for later recipes, like the one for assembling machine 3's, which could theoretically now be accessible at the beginning of the game with the right sorting!

# Why multipass?

I call these techniques "multipass methods" because I used to find what was reachable as the prereq shuffle progressed, rather than in a separate step beforehand. It was a key observation of Nifyr that the two steps could be disconnected: we can find the reachability sort, then use this to assign prereqs afterward. Later, the breakthrough above was inspired by this key insight.

The insight also allows some flexibility in *what order* we choose the prereqs in. For example, since we've already fixed what prereqs things can have, we can actually iterate over dependents in backward order, or even a completely random order altogether. Usually, a forward order is preferable, since the starting dependents are the most prereq-limited usually and should therefore be given first choice of prereqs. However, there are cases when different orderings can be helpful. This is used in technology delinearization in the current implementation of unified randomization, since processing dependents in a forward order creates an undesirably linear tech tree.

# The vision

I'm currently working on a potential method to come up with an initial sort that is likely to succeed with prereq shuffle using [slot scramble](Slot-scramble). A big issue is working with [contexts](Logic-with-contexts), which makes it so that the sort we create has to take into consideration that a single node could appear in the sort multiple times (up to once for each context it can have added to it). We also want to be able to potentially switch contexts for nodes, so that for example lava is on Gleba rather than Vulcanus. This requires more than just changing where it is in the sort, since within the sort it will still always have the lava context. I am open for any ideas on how to accomplish solutions to these two problems.

The reason I'm so interested in going further with this method is the implications a working version of it. See [the roadmap](Roadmap-(0.5.x)) for more information.