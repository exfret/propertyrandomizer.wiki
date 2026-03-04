Graph randomizations are those that change the fundamental game progression, like changing recipe ingredients, tech tree structure, etc. These are called "graph randomizations" because they operate by randomizing a graph of dependencies for encoding relationships like "to craft this recipe, you need these items." This is the fundamental difficulty with graph randomization: many methods easily lead to softlocks, so balancing is not just a matter of tweaking min/max values, but of designing algorithms in a clever way to prevent softlocks from ever occurring.

<p align="center">
  <img src="https://i.imgur.com/1jCC42W.png" width="400">
  <br>
  Changing tech prereqs is a graph randomization, but not changing tech costs
</p>