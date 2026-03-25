# Recommended reading order

I assume you've already visited [Home](Home), [know what a randomizer is](What-is-a-randomizer%3F), and if desired looked at the [roadmap](Roadmap-(0.5.x)). A starting must-read list is below.

1. [Graph randomization algorithms](Graph-randomization-algorithms), which explains the general idea of the complicated progression-changing algorithms.
2. [The page on dependency graphs](Encoding-dependencies), to learn about the most fundamental part of randomization algorithms, and how we encode basic game structure.
3. [Sorting](Sorting), for a core subroutine used for the content on the next page...
4. [Prereq shuffle](Prereq-shuffle), which covers the flagship randomizer algorithm. By this point, you should have some understanding of how the basic form of things work, and may even be able to code a version of some things like technology tree randomization yourself.

If, at that point, you want to go further and learn about what I'm *currently* working on, you should continue with the following pages.

8. [Simple logic implementation](Simple-logic) to get more familiar with the structure of the dependency graph in Factorio, so that you can tackle...
9. [Logic with contexts](Logic-with-contexts), which helps to paint a picture of some core problems from the Space Age's expansion addition of many planets and planet restrictions.
10. (Optional) [Slot scramble](Slot-scramble) will make you familiar with a key method I use in first pass (which I don't yet discuss in depth, but will in the future); first pass is then covered in...
11. [Multipass methods](Multipass-methods), which ties everything together and shows a way to potentially accomplish those 0.5.x milestones.

At any point, you can also come back here or visit the [glossary](Glossary) for reference help.

# Page dependency graph

Currently under construction. Will show a "dependency graph" of how the concepts in all the pages build on each other.

# List of pages

Pages not listed are unfinished, or were finished after the last update of this page.

[Home](Home): The landing page of the wiki.

[Contributing](Contributing): For getting people started quickly with helping out.

[Directory structure](Directory-structure): Outlines the purpose of all major files in the randomizer.

[Encoding dependencies](Encoding-dependencies): Goes over the basics of logic and dependency graphs.

[Glossary](Glossary): Key terms used.

[Graph randomization algorithms](Graph-randomization-algorithms): An introduction to what a graph randomization is.

[Index](Index): This page.

[Logic with contexts](Logic-with-contexts): The new logic system built for Space Age's multi-planet complication.

[More about prereq shuffle](More-about-prereq-shuffle): Goes over important prereq shuffle details that the main page on the algorithm couldn't cover.

[Multipass methods](Multipass-methods): Discusses the state of the art techniques for overcoming the core issue with prereq shuffle, of preserving progression order too much.

[Prereq shuffle](Prereq-shuffle): Introduction to the flagship randomization algorithm.

[Reflection](Reflection): Talks about "reflecting" the changes in the dependency graph onto the original game structure.

[Roadmap (0.5.x)](Roadmap-(0.5.x)): Goes over the vision I had for the randomizer around March 2026 during the 0.5.x updates.

[Simple logic](Simple-logic): Goes over the dependency graph implementation in randomizer in more detail.

[Slot scramble](Slot-scramble): Covers a more complicated algorithm potentially useful for multipass methods.

[Sorting](Sorting): Discusses a key step in the randomization process involving the finding of a completion order for the game.

[What is a randomizer?](What-is-a-randomizer%3F): Answers the question of what a randomizer is and talks about the purpose of this mod.