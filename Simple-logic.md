_This page goes over the "old logic"/simpler implementation of the [dependency graph](Encoding-dependencies). It is recommended you are already familiar with the concept of a dependency graph before reading this. Although reading this will help you learn the [new logic](Logic-with-contexts), you can also jump straight into that if you want the most current, more complex version of logic._

# Basic structure

The first version of the dependency graph in Factorio, and to a large extent the second version with contexts, is simply implemented as a table in Lua holding nodes. A node has the following fields:

1. `type` for the "type" of thing in factorio this represents.
2. `name` to further identify the node.
3. `prereqs`, which is a list of type/name tables representing the nodes with edges coming into this one.
4. `dependents`, which is also a list of type/name tables, this time for nodes that this one connects into.

Other than metadata used for keeping track of corresponding prototypes/Factorio objects, that's it.

# Node types

It's best to look into the code directly for the exact node types. Some of the most important, as of the writing of this, are listed below.

**TODO:** List common nodes

# Optimization

**TODO:** Go over lookups

# Specifying to surfaces 

**TODO:** Go over surface node duplication and switch into talking about contexts