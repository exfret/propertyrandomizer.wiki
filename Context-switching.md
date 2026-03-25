_This page assumes knowledge of [multipass methods](Multipass-methods), which themselves are their own rabbit hole; I recommend consulting the [index](Index) for the reading order._

# THIS PAGE IS A WIP

# What is context switching?

Context switching is a potential method for getting the first pass sort when using [multipass methods](Multipass-methods). The goal is to create a more random list of pebbles (node-context pairs) from which prereq shuffle will be able to compute *context reachability* (which we cover more below) to produce a valid randomization. Thus, there are two main requirements:

1. The list must be valid in the sense that no matter how prereq shuffle runs, it never produces a result with a softlock.
2. The list must be likely to lead to a success by prereq shuffle (i.e.- never running out of valid prereqs)

One issue with coming up with a list of pebbles is deciding on their contexts. Since we are dealing with space age, where things can get unlocked in multiple different ways, we need to specify in the new unlock order not just *when* things are unlocked, but also *how*. This seems difficult to do without just guessing, so I decided to return to the old strategy of taking advantage of the structure the game already has, where we stick to the same contexts structure.

For example, say we have five nodes, A, B, C, D, and E and that we find an unlock order as below. So A is unlocked on the light green (which could represent Nauvis, the starting planet), and later on the orange and purple (maybe representing Vulcanus and Fulgora). We then switch around where nodes appear, but keep the ordering of the contexts the same.

<p align="center">
  <img src="https://i.imgur.com/gGbfMhg.jpeg" width="500">
  <br>
  We try to turn the top picture into the bottom, so the structure
</p>

By keeping the contexts the same, we (hopefully) increase the chance that prereq shuffle succeeds by keeping to a structure (the original game) that already had a completion order. However, there are some issues with the above example. First of all, we 

TODO: Need to permute letters rather than where they are
TODO: Some edges staying with letters

# Context reachability

# Limitations

TODO: Is this arbitrary?