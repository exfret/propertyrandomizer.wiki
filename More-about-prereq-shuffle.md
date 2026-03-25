_This page covers the [prereq shuffle](Prereq-shuffle) algorithm in more detail. It is recommended that you read the page on its basics first._

# Overview

This is mostly a dumping page for "extra details that I didn't get to mention in the main introduction." It's probably best to jump to the specific section that might answer some confusion you're having when it comes up. Alternatively, you can read this all at once if you have the time, as the concepts here are still important.

# Dealing with OR's

The [main page](Prereq-shuffle) mentions a way to deal with OR nodes, but does not go into it in depth. Here, we explain the method in more detail. The insight is that an AND for one input is exactly the same as an OR for one input: both are true exactly when that input is true.

<p align="center">
  <img src="https://i.imgur.com/MU8UCpK.jpeg" width="400">
  <br>
  The truth tables are the exact same
</p>

If only our OR nodes had exactly one input! The trick is to look at the incoming *edges* for an OR node. Note that each edge trivially only has one "incoming" connection/start point by definition (I don't know what it would even mean if an edge started from multiple spots, to be honest). We'll use a *subdivision* of the dependency graph. A subdivision (also used for randomization in general, including in slot scramble) is an operation on the dependency graph where we split up the graph edges with new nodes. Below demonstrates the subdivision of a graph by two extra nodes.

<p align="center">
  <img src="https://i.imgur.com/hVuMSbD.jpeg" width="400">
  <br>
  The extra nodes are highlighted in yellow
</p>

In what follows, we'll use a one-node subdivision (in contrast to above, which is two-node). So, we could start with the following graph (where I'm using orange to represent OR nodes and BLUE for AND nodes as usual).

<p align="center">
  <img src="https://i.imgur.com/EMM0zHM.jpeg" width="400">
  <br>
  The orange ones are problematic!
</p>

Now, we subdivide the OR node prereq edges with new AND nodes. Technically, they "should" be OR nodes, but since OR's and AND's are equivalent with just one incoming connection, this doesn't break anything!

<p align="center">
  <img src="https://i.imgur.com/qOwaEll.jpeg" width="400">
  <br>
  Again, the new nodes are highlighted in yellow
</p>

These nodes are now randomized separately, as if each one were its own item/fluid/whatever OR node. This corresponds to randomizing the *ways* you get an OR node rather than the OR node all at once. Just to wrap up, here's another more concrete example. Recall that kovarex enrichment process has a loop with it, which is okay because the items there are OR nodes, so are allowed to have those "backward" edges.

<p align="center">
  <img src="https://i.imgur.com/MYON2wL.png" width="400">
  <br>
  The graph with the loop again!
</p>

By adding the new AND nodes in the one-node subdivision, we can still only focus on AND nodes for prereq shuffle, but still secretly be changing the OR nodes as well. (By the way, I call the special AND nodes create in the subdivision "orands." It's a silly name, but I like it.)

<p align="center">
  <img src="https://i.imgur.com/woOd7gm.png" width="400">
  <br>
  Orands is a silly name for a technical concept
</p>