_This page goes over the newest version of logic/the dependency graph in the randomizer. It is recommended that you have read about the [old version](Simple-logic) first, or at the very least have working knowledge about [dependency graphs](Encoding-dependencies). It will also help to read the page on [topological sorting](Sorting)._

# The problem

The Space Age expansion for Factorio makes it so that recipes could be reachable in fundamentally different ways. In the page on [old logic](Simple-logic), we discussed one way to solve this, but really that's just a band-aid. It doesn't address the fundamental issue, which is that the *ways to reach something are different*. It's not that the recipes themselves are different on each planet (which is what having different nodes for each planet *should* represent).

So, we need to address this as a problem with reachability, not with 

I could get into the many reasons for

# Drawbacks

TODO: Discuss "maybe this was overkill"