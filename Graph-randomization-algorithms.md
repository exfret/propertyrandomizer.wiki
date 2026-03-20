# Overview

Graph randomizations are those that change the fundamental game progression, like changing recipe ingredients, tech tree structure, etc. These are called "graph randomizations" because they operate by randomizing a graph of dependencies for encoding relationships like "to craft this recipe, you need these items." This is the fundamental difficulty with graph randomization: many methods easily lead to softlocks, so balancing is not just a matter of tweaking min/max values, but of designing algorithms in a clever way to prevent softlocks from ever occurring.

<p align="center">
  <img src="https://i.imgur.com/1jCC42W.png" width="400">
  <br>
  Changing tech prereqs is a graph randomization, but not changing tech costs
</p>

Graph randomization is composed of several parts, each building on the last. It's recommended that you work in order, starting from basic reachability logic. It's not required that you know the "full picture" before working on a specific part. Here is an overview of these parts:

* **Logic:** Construction of graph of dependencies, also called game logic, which is described [here](Encoding-dependencies)
* **Sort:** The "topological sort" algorithm that finds what is reachable in what ways at each stage of the game, described [here](Sorting)
* **Randomize:** The algorithms that scramble the dependency graph in clever ways, described below
* **Reflect:** The changes in the dependency graph are reflected onto the original game, described [here](Reflection)

The diagram below shows the order in which parts can be learned.

<p align="center">
  <img src="https://i.imgur.com/HpOiCfz.jpeg" width="400">
  <br>
  Reflection requires knowing logic, randomization requires knowing logic and sorting
</p>

If you know some things about game randomizers already, it is recommended that you still work through this documentation as I often use different methods from the standard way that randomizers work.

# The algorithms

The primary algorithms involved in the randomizer are [prereq shuffle](Prereq-shuffle) (the primary/flagship one) and [slot scramble](Slot-scramble). I would read through the pages in the order listed on the [index](Index) to learn more.