# Main control flow

The main control flow happens in the final data stage pass and is as follows:

1. Enter through **data-final-fixes.lua**
2. Settings are loaded in **config.lua**
3. Logic is built (if necessary) for graph randomizations
   1. **lib/graph/build-graph.lua** is used for the older graph randomizations
   2. **new-lib/logic/init.lua** is used for newer randomizations (the ones in the **unified** folder)
4. Graph randomizations are run, since they are more sensitive
5. Numerical and miscellaneous randomizations are called
6. Final fixes are applied and any warnings (like potential softlocks) are stashed to be reported to the user during game start

# Main files and folders

Below is a list of the important directories and files. Less important parts of the project are left out.

```
root
|- helper-tables
|  |- spec.lua .................... List of all randomizations
|- lib
|  |- graph
|  |  |- build-graph.lua .......... Old game logic
|  |  |- top-sort.lua ............. Old topological sort logic
|  |- random
|  |  |- rng.lua .................. Random number generation library
|- new-lib
|  |- graph ....................... Includes new topological sort
|  |- logic ....................... New game logic
|- randomizations
|  |- graph ....................... Graph randomizations (change fundamental game progression)
|  |  |- unified .................. New unified graph randomizations (run all at once); use new logic/new-lib
|  |- misc ........................ Silly randomizations that aren't just changing a number
|  |- numerical ................... Simply numerical randomizations
|- config.lua ..................... Settings parsing
|- data-final-fixes.lua ........... Entry point for randomization
```

# More detailed list of major files and folders

The following is a more complete description of the project. It still does not list every file.

```
root
|- compat ......................... Specific hard-coded compatibility data, like recipe blacklists for vanilla
|- helper-tables .................. Configuration data relevant in data and control stage
|  |- categories.lua .............. Important categories of prototypes
|  |- constants.lua ............... Mostly balancing constants
|  |- spec.lua .................... Lists all randomizations
|- lib ............................ Library of utility capabilities
|  |- graph ....................... Dependency graph tools and old logic creation
|  |  |- build-graph.lua .......... Builds the main game logic (what recipes need what items, etc.)
|  |  |- flow-cost.lua ............ Algorithms for approximating the "cost" of a recipe/item/fluid
|  |  |- graph-utils.lua .......... Utilities for handling the graph made in build-graph.lua
|  |  |- top-sort.lua ............. Algorithm to "topologically" sort game requirements and find everything that is reachable
|  |- random ...................... RNG library
|  |  |- rng.lua .................. Utilities for random functionality; shuffling tables, choosing random numbers, etc.
|  |- dupe.lua .................... Duplicates feature
|  |- patching.lua ................ Utilities for working with data.raw
|  |- reformat.lua ................ Reformatting of prototype properties (mainly graphical) for easier randomization
|  |- trigger.lua ................. Library for working with nested trigger effects tables
|- locale ......................... Localisation files
|- new-lib ........................ New version for much of the core library functionality, eventually will replace old lib
|  |- graph ....................... Tools to work with the new logic graph
|  |  |- extended-sort.lua ........ Most recent version of topological sort algorithm, uses contexts system with abilities
|  |  |- graph-utils.lua .......... Utilities for working with new dependency graph
|  |- logic ....................... Core game logic (now split from graph utilities)
|  |  |- init.lua ................. Entry point for constructing graph
|  |  |- logic-utils.lua .......... To make working with and constructing logic easier
|  |- lookup ...................... Constructs lookup tables (like from entities to items building them)
|  |  |- init.lua ................. Entry point for lookup table construction
|  |- data-utils.lua .............. Newer utilities for working with data.raw
|- randomizations ................. Randomization algorithms
|  |- graph ....................... Graph randomizations (change fundamental game progression)
|  |  |- unified .................. New unified graph randomizations (run all at once); use new logic/new-lib
|  |  |  |- handlers .............. Code for each individual unified randomization
|  |  |  |- execute.lua ........... Master file for running all the handlers
|  |  |  |- first-pass.lua ........ WIP initial re-ordering step to allow larger progression breaks
|  |  |- entity.lua ............... WIP wacky slot scramble based randomization
|  |  |- item-new.lua ............. New item randomization that allows bigger progression breaks
|  |  |- recipe-tech-unlock.lua ... Randomizes where recipes are unlocked in the tech tree
|  |  |- recipe.lua ............... Heavy-duty recipe ingredient randomization
|  |  |- technology.lua ........... Randomizes technology prerequisites
|  |- misc ........................ Silly randomizations that aren't just changing a number
|  |- numerical ................... Simply numerical randomizations
|  |- fixes.lua ................... Runs after randomizations to tie up loose ends
|  |- master.lua .................. Requires all randomization files
|  |- prefixes.lua ................ Runs before randomizations to prepare prototypes
|- scripts ........................ Control-phase code
|  |- gui.lua ..................... WIP randomizer view with setting configuration tab and dependencies explorer
|- tests .......................... Code used for testing; some of this runs in-line even during production
|- config.lua ..................... Loads and parses settings, sets global configuration variables
|- control.lua .................... Control phase entry point
|- data-final-fixes.lua ........... Main entry point for mod, randomizations run from this phase
|- prepare-release.sh ............. Runs tests, removes development files, zips mod, etc. for release
|- run-tests.sh ................... Runs mod on several seeds/settings, in addition to unit tests
|- settings.lua ................... Settings prototype definitions
```

# Acknowledgements

There were large code contributions from Nifyr not included above. These are not currently being used to a large extent, but have greatly influenced the randomizer's development and still contain novel approaches that I haven't yet integrated into the newer libraries, so could be useful for someone wanting to get ideas.