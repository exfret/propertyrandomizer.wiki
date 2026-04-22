_This page is about the basic version of [context switching](Context-switching), so that people can learn about it with less background. It's still recommended to have knowledge of what a [dependency graph](Encoding-dependencies) is and how we normally find a [path](Sorting) through it._

# The big plan

The fundamental approach to randomization can be summarized as follows:

1. Find a way to complete the whole game, or in other words a valid sorting of its dependency graph.
2. Choose new prerequisites for each node to be randomized, such that those prerequisites come before that node in the sort we just found.

The condition in (2), "those prerequisites come before that node in the sort we just found," forces the same completion order to still be valid. Thus, there is at least one way for the whole game to still be completable. For example, consider the following simplified snippet of vanilla Factorio's dependency graph.

<p align="center">
  <img src="https://i.imgur.com/erLXLzB.jpeg" width="600">
  <br>
  A simplified vanilla dependency graph
</p>

The following would be a valid randomization of it:

<p align="center">
  <img src="https://i.imgur.com/F8MO5Sn.jpeg" width="600">
  <br>
  Notice every edge still points forward
</p>

Here is the same graph expanded out so that it is easier to understand:

<p align="center">
  <img src="https://i.imgur.com/4WHBWrw.jpeg" width="500">
  <br>
  No cycles!
</p>

Now say we add a backward edge from electronic circuits to copper cable (maybe you now need to make copper cable in an assembling machine, which requires electronic circuits). This creates a loop, but requires a backward edge:

<p align="center">
  <img src="https://i.imgur.com/trf4RAc.jpeg" width="600">
  <br>
  Uh oh, it's a backward edge
</p>

Since there is a backward edge, this would not be allowed by our algorithms, and this is a good thing, because look at what the result would have been.

<p align="center">
  <img src="https://i.imgur.com/CQuMwOE.jpeg" width="500">
  <br>
  Cycles!
</p>

Keep in mind that not every backward edge is evil. Sometimes, you can have a backward edge and the game is still completable. But we have to always be suspicious, since we won't necessarily know until it's too late. Any backward edge will break the *guarantee* of completability, so we don't allow any.

# The boring effect

If we use a sort on the original graph, then 