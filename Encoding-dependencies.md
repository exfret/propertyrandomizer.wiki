_I recommend giving the page for [graph randomizations](Graph-randomization-algorithms) a look first before reading this._

A **dependency graph**, also referred to as the **game logic**, is a mathematical structure that represents fundamental game progression. The underlying object is a directed graph, where nodes correspond to abilities, like "ability to craft an iron plate" or "ability to mine uranium." While these abilities often line up with things in the game (like iron plates and uranium ore in the last example), this is not always the case. For example, logic might contain a node for "ability to travel between planets."

TODO

...For example, in my dependency graph there is a node for ``ability to travel between planets", which does not nicely correspond to a single thing in the game. \textbf{Additionally, there are relationships between these nodes}, such as ``if you're able to do this thing, then you can do this other thing" (like a recipe that crafts an item), or ``you must be able to do all these other things to do this one thing (like a bunch of items that are all needed to perform the crafting of a recipe). The nodes and relationship can be represented in graphical as shown on the next page. (More formally, a dependency graph is a directed multigraph with some auxiliary data about the nodes and connections for those of you who know what that means).
