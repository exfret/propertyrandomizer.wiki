# Before you start

## Using the data stage debugger

_If you don't know what the data stage debugger is, or if you don't use it, you can skip this section._

Before you jump in, keep in mind that **it is not recommended to use the Factorio data stage debugger with the randomizer**. Without exaggeration, the debugger increases load times by two orders of magnitude. (This isn't to disparage it; it is just the way it is).

Unfortunately, the randomizer runs complex algorithms that take 10-20 seconds to load on my machine (up to a minute on others), which means it could take 10 minutes to an hour to finish with graph randomizations enabled. Even the other parts of the randomizer have not been optimized from their usual 1 second load time down to the <0.1 seconds that would make the data stage debugger bearable. I have no future plans to do this either, so even if you aren't working on the complex algorithmic part, it will take a long time to load.

It is recommended you instead make good use of `log` statements for debugging and sprinkle asserts/testing throughout the code as you see fit. There is also a script in the repo for unit testing, which I may document and make more accessible in the future.

# Prerequisite knowledge

_If you already know Factorio modding (and some knowledge of discrete mathematics/graphs if you want to contribute to the more complicated parts of the mod), then you are already set and can skip this section._

General programming knowledge is the only thing you need to know to contribute to this project. The project is mainly in Lua, which is easy to pick up as long as you know another procedural language. Although Factorio uses a special version of Lua, most concepts translate and so [the reference manual](https://www.lua.org/manual/5.5/) for Lua is still the best source for learning the language.

You should also give the [Factorio API](https://lua-api.factorio.com/stable/) a look to get familiar with it. Though, parts of this mod are uniquely independent of the modding API, so you don't necessarily need deep knowledge of the API or the game to contribute. In particular, the main [randomization algorithms](Graph-randomization-algorithms) are basically independent of the game. However, they do require the ability to think critically about graphs (in the computer science sense).

There are help channels in the unofficial [Factorio discord server](https://discord.com/invite/factorio) that are very helpful if you have difficulties. Finally, you can find links there for getting started with Factorio modding. You can also join [my own discord server](https://discord.gg/ebHX7Yek9T) for questions specific to the randomizer.

# Getting started

If you just want to give the mod a look, you can check out [how it's organized](Directory-structure) first to orient yourself.

There are many ways to contribute:

1. Fixes to current randomizations
2. Creating new randomizations
3. Expansion of game logic
4. Work on the fundamental graph algorithms

For 1 and 2, you can simply jump right in! For 3 and 4, I recommend you read [randomization algorithms](Graph-randomization-algorithms) and in particular become familiar with the way I construct [the game logic](Encoding-dependencies) first.