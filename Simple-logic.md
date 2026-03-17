_This page goes over the "old logic"/simpler implementation of the [dependency graph](Encoding-dependencies). It is recommended you are already familiar with the concept of a dependency graph before reading this. Although reading this will help you learn the [new logic](Logic-with-contexts), you can also jump straight into that if you want the most current, more complex version of logic._

# Purpose of this page

While we've already talked about [dependency graphs](Encoding-dependencies) in general terms, there are some specifics about the *implementation* of randomizer's dependency graph that may be useful. Most of this can be figured out simply looking at the source code, so reading this is not strictly necessary.

# Basic structure

The first version of the dependency graph in Factorio, and to a large extent the second version with contexts, is simply implemented as a table in Lua holding nodes. A node has the following fields:

1. `type` for the "type" of thing in factorio this represents.
2. `name` to further identify the node.
3. `prereqs`, which is a list of type/name tables representing the nodes with edges coming into this one.
4. `dependents`, which is also a list of type/name tables, this time for nodes that this one connects into.

Other than metadata used for keeping track of corresponding prototypes/Factorio objects, that's it.

# Example node types

Below is an image of common node types with arrows from one node to another when the first depends on the second. Red nodes are AND's and yellow nodes are OR's.

<p align="center">
  <img src="https://i.imgur.com/zH6kH6H.png" width="500">
  <br>
  This is an extremely simplified model for conceptual aid and not accurate to actual code representation
</p>

It's best to look into the code directly for the exact node types. Some of the most important, as of the writing of this, are listed below. Sub-lists below each node type show common prerequisite dependencies for that node type. The dependencies listed are simplified to better paint a conceptual picture and not completely accurate. **This is a simplified conceptual model.** In particular, there are many extra *intermediate nodes*, the purpose of which is covered in the section below. Also note special space age based nodes are covered in the section on surfaces.

1. **build-entity (AND):** The ability to build an entity.
    1. Depends on any **item** nodes for items placing the entity.
    2. Depends on any **surface** nodes with tiles on which the entity can be built.
2. **fluid (OR):** Ability to create a fluid and hold it somewhere.
    1. Depends on **recipe** nodes that create the fluid.
    2. Depends on **mine-entity** nodes for resources like crude oil patches that produce the fluid.
    3. Depends on **operate-entity** nodes for offshore pumps that create the fluid.
3. **item (OR):** Whether an item can be "gotten"/held in some inventory.
    1. Depends on any **recipe** nodes for recipes producing this item.
    2. Depends on **mine-entity** nodes for entities that give this item when mined.
4. **mine-entity (AND):** The ability to mine an entity, including access to the entity and any mining fluid, etc.
    1. Depends on the **spawn-entity** node to access this entity.
    2. Depends on an **operate-entity** node for something that can mine this entity (usually the player character, which is always operable, or a special mining machine in the case of some resources that can't be hand-mined like uranium ore and crude oil).
5. **operate-entity (AND):** Power, heating, and anything else needed for a machine-like entity to actually work.
    1. Depends on the **spawn-entity** node for this entity.
    2. Depends on a few other special nodes not covered here, such as fuel if a burner-powered machine, electricity (which is its own rabbit hole), any special fluids (in the case of steam engines, etc.), and so on.
6. **recipe (AND):** Whether a recipe can be crafted. Includes operability of the machine to craft it as well as the ability to unlock it with a technology.
    1. Depends on any **items** in the recipe.
    2. Depends on any **fluids** in the recipe.
    3. Depends on the ability to craft recipes from this recipe's **recipe-category**.
    4. Depends on **technology** nodes to unlock this recipe.
7. **recipe-category (OR):** The ability to craft recipes of a certain type (like "chemistry" recipes) using a corresponding machine.
    1. Depends on **operate-entity** for buildings that can craft from this recipe category.
8. **spawn-entity (OR):** Ability to come across the entity in the world. This usually happens via autoplaced entities on planets that the player has access to, or via being built.
    1. Depends on the **build-entity** node for this entity.
    2. Depends on any **surface** node where this entity is autoplaced.
9. **surface (OR):** Whether a player has access to a specific surface, including planets and space surfaces.
    1. Automatically satisfied as a source node when it comes to the starting planet (in vanilla Factorio, this is Nauvis). See the section on surfaces below for more info when it comes to other surfaces.
10. **technology (AND):** Researchability of a technology.
    1. Depends on prerequisite **technology** nodes.
    2. Depends on **item** nodes for the science packs needed.
    3. Depends on **operate-entity** nodes for a lab to conduct research.

# Optimization

The actual dependency graph is a bit more complicated. Here is a similar image to the above one showing the state of the old logic node type dependencies early in development.

<p align="center">
  <img src="https://i.imgur.com/savZNNW.png" width="500">
  <br>
  Blue represents SOURCE nodes (AND's with no prerequisites) and gray nodes were works-in-progress at the time this image was created
</p>

Even the above image is not a complete picture, as some node types have been added since this image was made. However, it should at least be of a similar scale. Also note that above are the node *types*. Each type will have many instances. So "item nodes" are a type of node, with instances including things like iron plates, copper plates, etc. Hopefully, this gives an appreciation of the scale of the graph. In the next section, we cover why the graph is so large.

Due to scale, it is important to optimize the graph and reduce node instances and connections when possible. Thus, entity nodes are only created for relevant entities, so for example excludes explosions. These are technically entities for engine purposes, but don't lead to any sort of progression like new items or crafting capabilities, so are ignored during graph creation. Lookup tables are also created beforehand to aid during graph construction. The code for them could be improved; see [here](https://github.com/exfret/propertyrandomizer/issues/19) for more info.

# Intermediate nodes

One reason there are so many node types is that the structure of a node is extremely slick, causing more nodes to be necessary for complex logic. In particular, nodes are only OR or AND, so a more complex boolean combination requires separating out nodes. For example, the condition for whether a recipe can be unlocked is an OR across technologies that unlock them (it only requires one unlocking recipe). However, recipes are AND nodes, so a new node type is actually created for each recipe not enabled from the start, a `recipe-tech-unlock` node, which is an OR node and depends on all techs that could unlock its corresponding recipe.

This is not as huge a drawback as it seems. First, many algorithms, like the sorting algorithms (which have already become increasingly complex), can be made simpler when nodes only have two possible logical types. Second, randomizer's logic does not introduce unnecessary semantics, like which things are locations and which are unlockables (these semantics can be helpful in some games, especially in metroidvanias, but aren't so applicable to Factorio). Third, and most important, randomizer takes the approach of randomizations corresponding exactly to edge changes in the dependency graph. Thus, more *types* of connections lead to more flexibility in what randomizations can be done.

In fact, *spoof* nodes/edges are sometimes added during randomizations to allow for extra possibilities, showcasing how extra nodes/edges can be useful for randomization. For example, a "spoofed" spoil result node might be created that communicates to the randomization process that anything could spoil. This then allows any item to enter the pool for *potentially* spoiling. This is useful since randomization algorithms like [prereq shuffle](Prereq-shuffle) only allow allow edges to come from nodes that already had out-edges.

Still, though, this process is brittle, as many logical operations like "having at least half of these prerequisites" cannot be encoded easily. (Since OR/AND form a [complete](https://en.wikipedia.org/wiki/Functional_completeness) gate set, everything is at least still *possible*, but graph size and organization could suffer). Additionally, even accounting for randomizer having more complete logic than other randomizers, like archipelago, the size of its dependency graph is much larger, as shown below.

<p align="center">
  <img src="https://i.imgur.com/gce3Fzb.png" width="500">
  <br>
  Even the unofficial space age dependency graph for the archipelago randomizer is much smaller than the randomizer's base game one
</p>

A future project could be simplifying and expanding the capabilities of logic.

# Compat nodes

"Compat" nodes are used to enforce certain constraints that aren't logically necessary, but needed for a reasonable gameplay experience. These include things like "early enough mining drills," "early automation," etc. They're created by making extra edges (similar to as in *spoofing*) *from* the thing that we want to be early *to* a milestone that we'd like it before. For example, we might make an edge from the first assembling machine to any technologies requiring at least two science packs so to force it to be buildable within the first science pack.

Sometimes, we add extra nodes, too, like a special "assembling machine" node that is an OR over assembling machines, and use that node. This is so that we don't have to choose specifically for the first one to be available, just *some* assembling machine to be available early.

# Specifying to surfaces

So far, this all applies to base game, which includes a single surface where things can happen on, where recipes can be crafted, where items can be mined, etc. Things get a lot more complex in space age, where there are many different surfaces. Moreover, things you can do on one might not be doable yet on another, or even "doable" at all. For example, there is are fluid types node in logic (as discussed above), so in particular there is the fluid-type *lava* node, corresponding to being able to produce and hold lava from Vulcanus. In the game, however, lava can't be barreled, and therefore can't be brought to any other planets.

<p align="center">
  <img src="https://i.imgur.com/2oR2wLf.png" width="500">
  <br>
  Green players can't be trusted; this one has lava on Nauvis, so they're a dirty cheater!
</p>

This isn't something we can just ignore, either. The recipe shown on that foundry is not strictly marked in the game files as Vulcanus-only, but effectively is locked to that planet since the lava ingredient can only be found there. (This was done for balancing reasons, as the lava recipes are very powerful).

<p align="center">
  <img src="https://i.imgur.com/x0MpAj4.png" width="500">
  <br>
  The green player has atoned for their sins and brought the lava back to Vulcanus
</p>

Thus, we *must* keep track not only of what is "doable," but also *where*. In simple logic, this is done with a "cross product construction," where each node that could exist differently on different surfaces is split into several nodes. So instead of just a "fluid: lava" node, there is one for each planet, and for the space platform.

<p align="center">
  <img src="https://i.imgur.com/0oTV2RS.jpeg" width="700">
  <br>
  The single node for the lava fluid is now six different nodes
</p>

The graph therefore sort of functions like six separate ones, except for a few key spots where the different "colors" of nodes intermingle. First, there are very specific situations where one color points to another. For example, one can drop down an item from a space platform onto any planet, so there is thus an edge from item nodes corresponding to the space platform toward every other node for items of the same type. Second, some nodes aren't specific to any surface, like technologies, which don't exist in-world and have "global" effects.

**Technical remark:** _It may seem to a seasoned Factorio player that if we're counting space and planets separately, there should be 5+7=12 types of surfaces (5 planets and 7 space locations, 2 of which don't have a corresponding planet), but almost all relevant properties in the API (like craftable recipes) are actually defined for *space platforms* rather than the places a platform can be. Confusingly, space platform prototypes in the API are called "surfaces," and have nothing to do with space surfaces, or surfaces as a control phase construct, or the surface concept for nodes here. Partly for that reason, I've switched to calling the different "areas" for abilities "rooms," which also aligns better with the terminology from other randomizers. Thus, the number of rooms is the number of space platform prototypes, plus the number of planet prototypes. The only drawback to this is that it feels a little wrong to call a whole planet the size of Earth simply a "room."_

The big issue with this approach is that randomization in this mod fundamentally proceeds via changing where edges point, but here there is extra meta-information for some edges. Namely, we need to keep track of the fact that changing the iron plate recipe ingredients doesn't *just* change the edge from iron ore to iron plates on Nauvis, but also on Vulcanus, Gleba, Aquilo, Fulgora, and the space platform. So instead of doing a simple operation like on the left, we have to do the thing on the right.

<p align="center">
  <img src="https://i.imgur.com/oQC8fjg.jpeg" width="700">
  <br>
  My head hurts
</p>

There are logical consequences too, apart from just "oh I have to manipulate this graph in a bit more complex manner." However, I'd rather tell you about my [solution](Logic-with-contexts) to the problem instead of ranting about the headaches this has caused.