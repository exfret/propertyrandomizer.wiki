_This page goes over a more advanced algorithm and at the very least requires basic knowledge of [topological sorts](Sorting) and the [dependency graph](Encoding-dependencies) in the first place. You probably should read the article about the primary algorithm, [prereq shuffle](Prereq-shuffle) first. Also, as this page is heavy on new vocabulary, it might be useful to reference the [glossary](Glossary) when needed._

# The goal

Recall that [prereq shuffle](Prereq-shuffle) cannot reorder a node B before a node A if B requires A in the original graph. This is because every [topological sort](Sorting) will then put A before B, and in a prereq shuffle a node can only use previous nodes in the sort as prerequisites. Slot scramble is a completely different algorithm that does not have this restriction, but is more unstable in that it fails more often, requiring a reroll or just a different seed. In general, more random algorithms will result in more failures.

Slot scramble works in a specific context, where we have some places for things to go, which we call *slots*, and some things that can go in those slots, which we call *travelers*. This is most commonly used in [first pass](Multipass-methods) and in item randomization, but we'll cover it in the context of randomizing the places where recipes are unlocked. The randomizer does not actually use this algorithm for this purpose, but it will be easier to explain in this simpler context.

Here, the "slots" are the places where recipes could be unlocked. For example, there are five slots in the "Electronics" technology for new recipe tech unlocks to be randomized to.

<p align="center">
  <img src="https://i.imgur.com/lixKF1k.png" width="500">
  <br>
  Each technology still will unlock the same number of recipes with this algorithm
</p>

The "travelers" are then the tech unlocks themselves. The goal is to randomize how slots match up with travelers in a way that still allows the game to be 100% completable. In this specific example, we're just randomizing where the tech unlocks are, but with some creativity, we can think of other things as existing in "places" as well. This is how item randomization is done: we separate an item into how to get it, and the actual item effects, which is how we can get things like atomic bombs as a starting ore.

# Permuting the lists

The first step in a slot scramble is to find a topological ordering of the graph before splitting nodes into their slot/traveler components. In this stage, there is no distinction between "slots" and "travelers" yet. So, maybe part of the ordering looks like this:

<p align="center">
  <img src="https://i.imgur.com/saTsNDo.jpeg" width="700">
  <br>
  The above are all recipe tech unlock nodes, maybe imagine some nodes between them, too
</p>

Once we have this, we split each node of the type we're separating (in our example case, the recipe tech unlocks) into two nodes rather than one; the first is the slot, and the second is the traveler.

<p align="center">
  <img src="https://i.imgur.com/hMxHjx0.jpeg" width="400">
  <br>
  The slot points toward the traveler in the new graph (on the right)
</p>

In the topological sort, we would now have a slot and traveler entry wherever the old split node was. So the above sorting would become the below one.

<p align="center">
  <img src="https://i.imgur.com/BDL6UuW.jpeg" width="700">
  <br>
  Note again that we're just putting recipe tech unlock nodes here; any other nodes would NOT be split!
</p>

**Technical note 1:** Both the slot and the traveler inherit the operation type of their parent/pre-split node. Since recipe tech unlock nodes are OR nodes, both the slot and traveler here would be OR nodes.

**Technical note 2:** Usually, all the prerequisites of a node (which usually correspond to how a node is made) get put going toward the slot, and all the dependents (which usually correspond to what the node "does") come out from the traveler, but this is not always the case. In item randomization, some special dependents stay with the slot, for example. We won't cover this in too much detail, however.

Unlike prereq shuffle, where we're deciding all the prerequisites for a given node at once, slot scramble just randomizes the slot to traveler connections. So, we only need to keep the sorted list of slots and the sorted list of travelers around. Since slots represent "how to get things," it is advantageous in slot scramble to preserve the topological order of the slots. This is because the ordering will guide us on a previously valid ordering for the slots, and preserving some order leads to higher chance of success. Also, since we're only keeping the structure of "the order we get things," we're not losing too much. (This is sort of a "trust me, I've tried with both lists shuffled before and it works better this way" thing rather than a hard truth).

On the other hand, we can't keep both lists in the same order. This is because the next step of the process involves iterating over all slots in an outer loop, then over all travelers in an inner loop, and trying to find matching travelers for each slot. So, this process would result in the "identity permutation" corresponding to assigning each slot to the traveler it used to be associated with before anyways.

<p align="center">
  <img src="https://i.imgur.com/FQJSb72.jpeg" width="600">
  <br>
  Slot 1 checks traveler 1 first, which is already valid, then so one for slot 2, slot 3, etc., resulting in the same matching
</p>

Thus, we need to shuffle the bottom traveler list and proceed as in prereq shuffle where we try to match that permutation as best possible.

<p align="center">
  <img src="https://i.imgur.com/JpbPNhA.jpeg" width="600">
  <br>
  We begin by finding a traveler to settle into slot 1, let's save traveler 3 is the first that works
</p>

The above shows a single step of the outer loop, which iterates over the travelers to find one for the given slot. The next step just for demonstration might look like this. Note that slot 2 skips checking trav 3 completely once it's taken by slot 1. Unlike prereq shuffle, maintaining a one-to-one correspondence between entries on the top and bottom lists is essential in slot scramble. This introduces a fundamental way for slot scramble to fail: if slot 3 above is *only* compatible with traveler 3 for some reason, then once slot 1 has taken it, slot 3 won't be able to find a matching traveler.

<p align="center">
  <img src="https://i.imgur.com/WUAy6zm.jpeg" width="600">
  <br>
  Slot 2, on the other hand, is guaranteed to get a matching traveler, since at the very least it can take traveler 2
</p>

Another way (the most common) is if "bad" travelers are chosen so that when we get to a slot, it is not reachable yet. For example, if we put the low density structure recipe unlock traveler in the place of the steam engine recipe unlock slot and don't otherwise rectify this situation with another way of producing power, then when we get to a slot for a non-trigger research, we'll not be able to reach it as we can't produce power for the lab to conduct the research. Since the slots (almost always) have all the incoming edges, this prevents the travelers and other downstream nodes from being ever satisfied as well, so that there is a softlock.

# Relationship to forward fill

This algorithm was inspired by forward fill, described [here](https://repository.lsu.edu/cgi/viewcontent.cgi?article=6325&context=gradschool_theses). Readers with familiarity with forward fill should be able to comfortably see the parallels and develop a deeper understanding of what is here as a result. Forward fill essentially proceeds by choosing a randomly available slot (termed "location" in the language of other randomizers) and choosing a random traveler (termed "item" in outside context) to put there. It then re-evaluates what "locations" are reachable and proceeds with another assignment step. There are many similarities here:

1. Both slot scramble and forward fill usually include extra logic to find travelers that will increase the chance that a traveler unlocks many more slots
2. Both proceed through the slots in a "forward" manner throughout the game
3. Both have troubles with "bottlenecks" where many different specific progression pieces are needed to get to later slots

However, there are also some important differences:

1. Slot scramble proceeds through the slots in topological ordering, whereas forward fill usually chooses a random available location
2. Slot scramble refers to a shortest completion path as reference when "stuck," which works well in the context of Factorio where there are many "extraneous" unlocks not needed for completing the game
3. Slot scramble works on arbitrary nodes with enough creativity rather than needing a semantic "location" and "item" distinction (I think this is the primary difference)
4. Slot scramble uses a "reservation" system that succeeds frequently enough to not need backtracking

I believe slot scramble can is therefore more ideal in specific contexts, especially within Factorio.

**A note on terminology:** We can think of slots as "homes" for the travelers, which they are scrambling to get matched to, thus the name. I'm not sure if this is the best terminology, but I wanted to depart from the usual "location/item" distinction in other randomizers due to the semantic overloading there. As with the recipe tech unlock example, not all "locations" are physical locations in the game, and not all "items" are actual pickups. This is especially problematic in the case of item randomization, where we would end up saying things like "this item item gets connected to this item location."

# The core loop

The big goal is to assign a traveler to each slot. Below is some lua (pseudo)code that summarizes the main routine. We can already see the two main failure cases.

```lua
-- Slot scramble version 1

for _, slot in pairs(sorted_slots) do
    if not reachable(slot) then
        error()
    end

    local found_trav = false
    for _, trav in pairs(shuffled_travelers) do
        if not is_used[trav] and is_compatible(slot, trav) then
            -- Create an edge from this slot to this traveler
            associate(slot, trav)
            is_used[trav] = true
            found_trav = true
            break
        end
    end

    if not found_trav then
        error()
    end
end
```

The above algorithm needs several optimizations before it succeeds frequently enough to be used in practice. The first easy one is to go through slots until we find a reachable one rather than adhering super strictly to the same topological sorting. However, we still suffer the primary enemy of slot scramble and all things happy and fun in the world of randomizers: bottlenecks. Naively, we'll quickly corner ourselves into a situation where *no* slots are reachable.

One way to solve this, which was initially the way item randomization worked, was to only use travelers that would have been reachable according to the old graph for slot assignment. For example, we wouldn't probably wouldn't end up replacing steam engines with low density structures as by the time we've reached the steam engine slot, low density structures are not yet available. Thus, we have something like the following helper function.

```lua
-- Vanilla reachable traveler subroutine

local function trav_is_vanilla_reachable(trav)
    -- The node corresponding to trav in the original graph will have the same key
    local trav_key = node_to_key(trav)
    -- orig_slot_trav_graph is the vanilla graph pre-randomization, but after the slot/trav split
    local trav_in_vanilla_graph = orig_slot_trav_graph.nodes[trav_key]
    -- remaining_slots should contain all the yet-unassigned slots
    local sort_info = top_sort_with_blacklist(orig_slot_trav_graph, remaining_slots)
    -- Find if trav is reachable in the original graph without using any of the unassigned slots
    if sort_info.reachable[trav] then
        return true
    else
        return false
    end
end
```

We then check this on every traveler as an extra check. But this has the massive disadvantage of completely nullifying our intention for slot scramble in the first place, which was to allow larger progression skips.

# Path methods and reservations

Fundamentally, we want a way to unlock more things when we get stuck. So there are two things going on here. First, we want to find travelers that are likely to unlock a lot more things. Second, we want to sense when we "are stuck" and use these travelers to get ourselves unstuck. For the first, we don't use just any "vanilla reachable" traveler, but rather ones that are also along a [critical path](Critical-paths). The second requires a little more finesse if we are to avoid backtracking, which is one of the primary motivations of slot scramble.

This may seem like an impossible task. After all, as soon as we get stuck, we would have to "undo" a previous move, right? The solution is to allow make these "undos" not change reachability, thus prevent an actual reset to an earlier state. This is done by having some matches between slots and travelers be not "satisfied" until later in the process. We don't make the connection from the slot to the traveler until later, so this tentative matchup can be switched out without worrying about undoing any work. After some thought/testing, a good rule of thumb seems to be to have slot-traveler matchups as tentative until the traveler is vanilla reachable (according to the helper function above). This expands our slot scramble pseudocode routine to the following.

Below, we also include the following new subroutines/variables. We don't give code for them here, but they should be clear how to implement, or at least make more sense after some more discussion below.

1. `slot_is_absolute_reachable` finds if a slot is now reachable in the randomized graph, using only the slot-traveler connections we've made so far. This has some intricacy with surfaces, which we'll discuss below.
2. Instead of keeping track of an `is_used` variable for the travelers, we keep track of the slot assigned to a traveler and check if this is `nil`.
3. `reservations` is a list of slots that have reserved travelers rather than connections that are now permanently decided. An edge is only added from slots to matched travelers when their reservations become permanent.
4. `update_reservations` finds vanilla reachable travs in reserved slots, and then makes their reservations permanent, and updates what's reachable (hopefully finding new slots).

```lua
-- Slot scramble version 2

for i = 1, #sorted_slots do
    -- Proposed slot-traveler match
    local found_slot
    local found_trav

    -- Repeatedly boot reservations until we've found a valid pair
    while true do
        for _, slot in pairs(sorted_slots) do
            if slot_is_absolute_reachable(slot) then
                for _, trav in pairs(shuffled_travelers) do
                    if trav_to_slot[trav] == nil and is_compatible(slot, trav) then
                        -- Create this connection as a reservation at first
                        found_slot = slot
                        found_trav = trav
                        break
                    end
                end

                if found_slot ~= nil then
                    break
                end
            end
        end

        if found_slot == nil then
            -- Beginning of reservation logic
            -- Boot a reserved slot in favor of travelers that are more likely to make more slots reachable
            -- We judge "likeliness" by whether they're vanilla reachable

            -- First, if there are no reservations to boot, this is a failure case
            if #reservations == 0 then
                error()
            end

            local booted_successfully = false

            -- Go through reservations in backward order, so that we don't try overriding earlier reservations more
            for j = #reservations, 1, -1 do
                local reserved_slot = reservations[j]
                local old_trav = slot_to_trav[reserved_slot]
                -- Try to find a new valid traveler
                for _, new_trav in pairs(shuffled_travelers) do
                    if trav_to_slot[new_trav] == nil and is_compatible(slot, new_trav) and trav_is_vanilla_reachable(new_trav) then
                         table.remove(reservations, j)
                         slot_to_trav[slot] = new_trav
                         trav_to_slot[old_trav] = nil
                         trav_to_slot[new_trav] = slot

                         -- Since trav is vanilla reachable, it will be found in update_reservations
                         update_reservations()

                         booted_successfully = true
                         break
                    end
                end

                if booted_successfully then
                    break
                end
            end
        end
    end

    slot_to_trav[found_slot] = trav
    trav_to_slot[found_trav] = slot
    if not trav_is_vanilla_reachable[trav] then
        table.insert(reservations, slot)
    end
    update_reservations()
end
```

Notice that we haven't used the critical path algorithm yet. This can be incorporated by first searching over things on the critical path when finding a traveler to replace one in a reserved slot, then only if we've failed to do so using an arbitrary vanilla reachable traveler. There are a few other details that were skipped over as well; refer to `randomizations/graph/item-new.lua` and `randomizations/graph/unified/first-pass.lua` for exact implementations.

Important to note is that vanilla reachability for travelers was only a heuristic to find ones that were likely to open up more slots. It is possible there are better heuristics out there. On the other hand, checking that a slot is "absolute reachable" is necessary to prevent softlocks.

# Limitations

There is some nuance with the notion of "reachable" when it comes to rooms. Reachability in the above algorithm is a binary concept (i.e.- either true or false), but as discussed, things can often be reachable in many ways that have to be kept track of. Currently, this is remedied by assuming a "canonical" location/way that a node is reachable. For example, lava is considered as belonging to Vulcanus. This has its limitations though in cases where a node may be considered as belonging to any of a number of surfaces, which is a potential improvement.

Also, slot scramble is a complex algorithm, and involves some ad hoc optimizations. This is in contrast to [prereq shuffle](Prereq-shuffle), which is clean and requires little configuration. Unfortunately, I think this is required for the complexity of what first pass requires, but simpler or more effective algorithms could be useful for the future.

# What's next

Slot scramble is important as it's my primary method of addressing the first pass of [multipass methods](Multipass-methods). I would suggest reading that next!