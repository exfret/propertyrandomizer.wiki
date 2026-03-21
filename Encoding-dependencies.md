# What is a dependency graph?

A **dependency graph**, also referred to as the **game logic**, is a mathematical structure that represents fundamental game progression. The underlying object is a directed graph, where nodes correspond to abilities, like "ability to craft an iron plate" or "ability to mine uranium," and edges correspond to dependencies of one ability on another. While the abilities/nodes often line up with real things in the game (like iron plates and uranium ore in the last example), this is not always the case. For example, logic might contain a node for "ability to travel between planets."

<p align="center">
  <img src="https://i.imgur.com/4ijjCyV.jpeg" width="400">
  <br>
  An example of a dependency graph for logistic science
</p>

Since the dependency graph encodes all the actions that we can do in a game, we can figure out what is "reachable" based on this graph alone. For now, you can think of "reachable" as meaning "having no loops," but the situation actually is more complicated than that. The ultimate goal will therefore be to randomize the graph in a "sensible way without introducing cycles." For example, we want to avoid situations like below, where we can no longer craft logistic science packs or iron gear wheels.

<p align="center">
  <img src="https://i.imgur.com/0uLN5cd.jpeg" width="400">
  <br>
  This dependency graph would correspond to if logistic science packs had themselves as ingredients
</p>

We'll go over more how this is done in the wiki pages about each specific randomization algorithm. For now, though, we need to show how we enrich the graph with even more structure to make randomization possible.

# Adding extra structure

The graphs shown so far have some limitations. The biggest one is that they only encode recipes, so data about technologies/crafting machines required for a recipe are completely lost. The dependency graph, for example, would still think of it being possible for logistic science to require engine units to unlock, since this makes no cycle in the current version. To fix this, we need to add nodes for everything in the game, not just recipes. Showing a complete dependency graph, or even going over every node type, would be infeasible on this wiki, so we instead list fragments of the complete graph below.

The different colors/shapes for the node borders represent different *types* of nodes, like an item node (ability to hold some item), a recipe node (ability to craft some recipe), etc. It is necessary to distinguish type and name of nodes because many nodes have the same name. For example, there is iron ore the _item_ and iron ore the _entity_ on the ground.

<p align="center">
  <img src="https://i.imgur.com/QMeKYHF.png" width="600">
  <br>
  A fragment of the dependency graph just for making a lab (credit: Kotrenn)
</p>

<p align="center">
  <img src="https://i.imgur.com/GztQNDH.png" width="600">
  <br>
  A fragment of the dependency graph for making power (credit: Kotrenn)
</p>

Another key piece of extra structure is that of `OR` nodes versus `AND` nodes. We have been treating reachability up to this point as essentially a conjunction ("and") over all the prerequisites. That is, a recipe needs _all_ its ingredients to be crafted. However, some things, like the ability to hold an item, only require one prerequisite/way to get them. You can get uranium-235 through uranium processing or through kovarex enrichment process, for example.

<p align="center">
  <img src="https://i.imgur.com/jnvb0no.png" width="400">
  <br>
  Only one of the arrows pointing to uranium-235 needs to be satisfied for it to be reachable
</p>

This shows that loops are possible in the dependency graph without actually preventing things from being reachable. However, sometimes loops would cause genuine softlocks, like in the below example.

<p align="center">
  <img src="https://i.imgur.com/iQn0PKy.png" width="400">
  <br>
  The difference here is that the item node uranium-235 is an OR node, whereas techs are AND nodes
</p>

# Next steps

Now that you know what a dependency graph is, you're ready to learn about our methods for [sorting](Sorting) the dependency graph for finding what's reachable in an efficient manner. This is a key part in all graph randomization algorithms. You can also learn about how we [reflect](Reflect) the changes in the graph onto the game itself. If you want to jump right into working on the dependency graph in the randomizer, it is recommended you first review the page on [its implementation](Simple-logic).