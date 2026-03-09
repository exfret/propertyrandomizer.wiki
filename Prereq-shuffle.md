_This page is best understood after you've read about the [dependency graph](Encoding-dependencies) and [sorting](Sorting)._

# The basic idea

At this point, we have an encoding for the game logic in the form of a [dependency graph](Encoding-dependencies) as well as a way of [finding a path through the game](Sorting), and the goal is to come up with a new dependency graph in a reasonable way from the original. (For how this translates into actual changes to the structure of the game, see the page on [reflection](Reflection)). Prereq shuffle is a way for doing this in a way that _inherently_ does not introduce softlocks. It does not even require backtracking.

The trick is to rely on an initial topological sort to decide on an ordering of what could come before something else. For an example, below is an example dependency graph and a topological sorting of it.

<p align="center">
  <img src="https://i.imgur.com/lOPhCK5.jpeg" width="600">
</p>

<p align="center">
  <img src="https://i.imgur.com/Rc3ZG0b.jpeg" width="600">
  <br>
  We will now choose new incoming edges for each of the blue underlined nodes
</p>

The goal will be to decide new prerequisites for each recipe (blue underlined in the second image). We go in order, so first consider the copper plate recipe. This has the copper ore and iron ore prerequisites available. Let's say we randomly happen to choose the iron ore as the prerequisite to the copper plate crafting recipe. Now, copper plates cost iron ore! This continues, so once we get to electronic circuits, we have iron ore, copper ore, iron plates, copper plates, and copper cable as valid prereqs/ingredients to choose from.

Since at the end, the same topological ordering still applies to our new graph, it is still completable (in the same order, no less). Below, we show a possible result of this process. Notice that the recipe to item connections haven't changed, just the connections from items to recipes, since we're only randomizing ingredients rather than results.

<p align="center">
  <img src="https://i.imgur.com/yJyOmzM.jpeg" width="600">
  <br>
  Note that the same topological sort still applies
</p>

# Adding constraints

The result of the above process is not particularly desirable. For example, copper ore is not used at all. The basic issue is that, while we've preserved the number of incoming edges/prereqs, we haven't preserved how many times something is used. To do this, we can simply keep track and remove a prereq from consideration when it has been used enough times. This would prevent iron ore from getting used twice above. In general, since there are the same number of outgoing connections/potential prereqs as incoming ones/prereqs needed, this forces each node to be used the exact same number of times as a prereq as before. Thus, copper ore will itself be an ingredient in exactly one recipe after.

<p align="center">
  <img src="https://i.imgur.com/eCC3swA.jpeg" width="600">
  <br>
  With the new constraint, iron ore can only be used once
</p>

A helpful mental model is to not view prereqs as existing in a pool, in which a prereq duplicated a number of times equal to the number of times it can be used. For example, the below dependency graph would lead to the following pool of prereqs.

<p align="center">
  <img src="https://i.imgur.com/3eB5GWA.jpeg" width="600">
  <br>
  Once a prereq is used, it is taken from the pool
</p>

The primary issue then becomes "running out" of prereqs. This happens because not every matching of prereqs to dependent nodes makes sense in Factorio. For example, if we're choosing recipe ingredients, we wouldn't want recipe B above to choose item X twice, since that would correspond to a duplicate ingredient, which isn't allowed. We could get into a situation, though, where item X is the only prereq we have left to choose. In general, there are a lot more constraints about valid matchings from Factorio-specific reasons, like not wanting the same prereq used in two different smelting recipes, not wanting fluids in a crafting recipe, etc.

One way to solve this sort of constraint satisfaction problem could be with backtracking, where we back up to an earlier state and make a different choice if we come across an unsolvable situation. Instead randomizer tackles the issue more head-on. The issue is fundamentally that there isn't enough freedom in what prereqs to choose from, so we fix that directly by introducing more prereqs. For example, we could introduce an extra "dummy" prereq for each item in the game. (We call it a dummy prereq because it doesn't correspond to an actual outgoing edge in the original graph, and thus is "fake"). This strategy comes with the drawback that outdegree/number of times used won't be completely preserved, but usually we get a good enough approximation. This would result in the following pool if applied to the above graph.

<p align="center">
  <img src="https://i.imgur.com/xXOOFNQ.jpeg" width="500">
  <br>
  Notice there are now 4 "Item X"s
</p>

# The shuffle

Until now, we've thought of the prereq pool as an amorphous blob, where we get a completely random prereq each time we want one from it. However, this actually introduces a subtle bias: prereqs that enter it earlier are more likely to be chosen earlier. This is simply because they have more opportunities to get chosen.

To combat this, we assign each prereq a unique priority at the very beginning, and choose the highest priority prereq. In essence, we fix a "desired ordering" of the prereqs, and try to stick to that as best we can. The implementation accomplishes this by putting all the prereqs in a list, and then shuffling that list. Then, the earliest reachable unused prereq in list is chosen at each stage. This is why the algorithm is called the "prereq shuffle." We can visualize this as a list of prerequisites at the top, and dependents on the bottom. Since the prereqs could appear multiple times in the pool, the top list can have repeats. The bottom list of dependents will never have repeats.

<p align="center">
  <img src="https://i.imgur.com/66wJNAB.png" width="500">
  <br>
  The top are items and the bottom are recipes
</p>

Now, we remove the previous connections to randomize them.

<p align="center">
  <img src="https://i.imgur.com/C7tTzsq.png" width="500">
</p>

We begin by choosing the prereq for the iron plate recipe. This time, instead of randomly selecting from the pool each time, we scan the prereq list in order to find that copper ore is the first prereq that can be reached before iron plates, or any of the later recipes we have yet to randomize.

<p align="center">
  <img src="https://i.imgur.com/sYZQH6Q.png" width="500">
</p>

We repeat this for the copper plate recipe, except now the iron plate item is reachable since the iron plate recipe that creates it was reachable. Since it is first in the prereq list, it gets chosen. This demonstrates how "later" items, like iron plates (compared to ores), can get used earlier due to the prereq shuffle strategy.

<p align="center">
  <img src="https://i.imgur.com/ViFsJSb.png" width="500">
</p>

Continuing, we get the following connections. Note that each prereq is only used once.

<p align="center">
  <img src="https://i.imgur.com/TVoYqcY.png" width="500">
</p>

The shuffle strategy also comes with the benefit that the dummy prereqs we mentioned in the earlier section can be put at the end of the shuffled prereq list so that they are only used if necessary (i.e.- if all the normal prereqs earlier on were not reachable/valid).

# Drawbacks

Although the prereq shuffle turns out to be quite a robust, flexible method, it does have its drawbacks. The primary one is that it does not randomize the large-scale structure of the game much. You'll never get huge progression skips like having atomic bombs as ore with prereq shuffle, for example. To accomplish this, it is necessary to use another algorithm with higher chance of failure, like [slot scramble](Slot-scramble), or introduce [multipass methods](Multipass-methods).