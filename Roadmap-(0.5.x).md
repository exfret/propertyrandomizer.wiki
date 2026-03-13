_You might want to visit the [full roadmap](Roadmap) as well._

<p align="center">
  <img src="https://i.imgur.com/YJWXSfP.jpeg" width="800">
  <br>
  My artistry nearly matches my modding capabilities
</p>

# The vision

I've mentioned in many places that I'm perhaps dreaming too ambitiously for the randomizer right now, and this has gotten in the way of a lot of bug fixing and polishing. Here, I hope to share the vision I have so that you can see why I am excited and why it might be worth putting off a well-polished mod for a while.

Advancements in the [prereq shuffle](Prereq-shuffle) algorithm, especially using [multipass techniques](Multipass-methods) developed after long conversations with Nifyr (who has contributed greatly to the randomizer) have given me hope that it is possible to design a randomizer in Factorio where the algorithm "fixes" earlier mistakes, or even inconsistencies that were there when it started. By "inconsistencies," I mean things like starting on Gleba.

This wouldn't be possible in vanilla, but perhaps the randomization algorithms can randomize things so that it *is* possible. Rearrange technologies, swap ingredients in and out, etc., **without hardcoding**. For example, say you get randomized to start on Gleba. Maybe the randomizer even decides to take advantage of local fauna and flora, and provide you with a crafting recipe you would have never seen from a nauvis-based randomizer?

<p align="center">
  <img src="https://i.imgur.com/si7sjv5.png" width="600">
  <br>
  Any planet start is in trouble! (jk)
</p>

This is not so far-fetched. The above image was *already* produced with new randomizer algorithms, albeit it required hardcoding, had balance issues, and was too unstable for release. To understand the technical side, definitely give the page on [multipass methods](Multipass-methods) a look. Given the hurdles, it might still not be possible to get satisfactory experience even with some clever optimizations. But right now, let's just think about what *could* be possible.

# Multipass system

With the multipass system, the randomizer is told a new order in which things should be unlocked, which could throw things completely out of whack. This is what allows forcing a Gleba start, for example. Since this is **automatic**, it can (theoretically, at least) be fully extended to mods, and potentially *other games* as well. Imagine a Maraxsis, or Cerys start, just by ticking a randomizer checkbox. And, moreover, a start that is *intrinsically tied* to those planets rather than just having some quick hardcoded hacks to dodge any softlocks.

<p align="center">
  <img src="https://i.imgur.com/wsXzPh3.png" width="600">
  <br>
  You'll have to live with just these Gleba image because the other planets were uncooperative
</p>

# Isolatability

Of course, this would all be still annoying with the constant planet jumping randomizer has. For that, I've designed a special [contexts system](Logic-with-contexts) that allows for a rich classification scheme of progression pieces like recipes as not *just* "reachable" or "not reachable," but also as "automatable on Gleba," "craftable in isolation on Vulcanus," "automatable on Nauvis, or craftable in isolation there, but not both," etc.

With this logic, I can potentially make guarantees like being able to craft ammo in space, and not needing to jump between planets a dozen times for trigger techs to unlock just to get some other planet's science going. No longer will you need to ship in resources to build a simple rocket silo, or to even just get started somewhere. *If it all works out,* the randomization process could be made to handle these extra isolatability/automatability constraints, too!

<p align="center">
  <img src="https://i.imgur.com/DYTFh3d.png" width="400">
  <br>
  With some extra logic, the randomizer was able to recognize calcite should not be intermingled with Gleba trigger techs
</p>

# Handlers

One of the truly exciting thing about the new approach is that more randomizations give the algorithms extra chances to "correct" things, and could actually therefore make them *more* stable. Thus, adding more randomizations will be a priority once the previous two pieces are in place. And trust me, I have quite a few... fun ideas for new randomizations. (Placeable biters and feisty furnaces may be on the menu...)

<p align="center">
  <img src="https://i.imgur.com/38Hz6Lv.jpeg" width="400">
  <br>
  What if we even randomized the fluids that appear on a planet, like lava on Aquilo?
</p>

# Duplicates

What *really* brings it together is the concept of duplication. Previously, I've discussed this in the sense of adding extra copies for key recipes/buildings/etc. so that getting screwed on one roll doesn't ruin a run. Well, I'm still doing this, but also I'm thinking *grander*. Imagine if you also randomized science packs for a longer game, or made more intermediate recipes, or more types of buildings in general? Since simple numerical changes can get boring, I'm planning on a companion mod that additionally introduces extra properties that can get randomized into things, like directionality (limited in how it can face, like in Rubia/Fun Mode), creative placement restrictions, and more!

<p align="center">
  <img src="https://i.imgur.com/xtGU73D.png" width="400">
  <br>
  The Factorio tech tree was so good they made a second one... and a third one... and then combined them all together
</p>

But even that isn't grand enough... what if you finally got off Nauvis just to find an auto-generated solar system of randomized unlocks, tiles, buildings, techs, all different each roll? Imagine seeing the picture below and each planet not just being a duplicate of another, but as part of a rich Universe all created automatically, incorporating the content of all your favorite mods, and providing a new experience simply by a quick modification of the randomization seed.

<p align="center">
  <img src="https://i.imgur.com/X44sQ4u.png" width="400">
  <br>
  Credit to Eloeri on discord for the image, which was made for their "planetary exclusion zones" mod, though Eloeri allowed me to borrow it for help with visualization
</p>

After hundreds of hours of work, *I don't know* if this is all even possible to truly tie together, even with the significant partial successes I've made. However, I think it's so cool that I'd gladly spend another few hundred to find out. (And maybe you're so inspired as to [help out](Contributing)).