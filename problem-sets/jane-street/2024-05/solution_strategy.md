# Solution Strategy

1. Get Familiar with the nx.graph library.

   - Notably colorings, printing graphs and what not.
   - Consider using jupyter notebooks
   - Figure out a way to get the may concepts of the solution documented and written out so it makes intuitive sense.

2. Solve the 5x5 problem.

## Rough steps that I remember

### Solve rows first

1. IDEA: It shouldn't be too bad to generate all the 11 digit numbers that satisfy the row hint up front. Potentially grouping by number of digits. Call this the SIMPLE_ROW_HINT_SET.
2. Next all combinations of valid black filled in squares can be applied, each of these is called a mask.
3. Now for each mask you break up the graph into sub graphs. Each sub graph will have a length and particular "coloring". This could be potentially represented as a tuple, like (1,3) would be a connected region of 1 followed by 3, and then (2,2) would just be 2 followed by 2. You can then map each tuple to a subset from the SIMPLE_ROW_HINT_SET. This computation should be cached instead of pre-computed, hard to predict what the set of tuples will be.
4. Now you should be able to easily fill in all possible valid numbers that satisfy each sub graph that the mask has broken the row into. I believe this is sufficient at this point, because the mask will have broken up the regions already so all the rules should be satisfied.

### Combine row solutions

1. Once all row solutions have been found, you can start combining solutions of adjacent rows.
2. It may make sense to organize the row solutions based on the mask because certain masks are incompatible with each other right off the bat.
3. Start with the two rows that result with the smallest number when their respective number of candidate solutions are multiplied together.
4. Then, take the cartesian product of all unique masks of the row solutions. Only check the combined rows that have masks that are compatible with each other.
5. For each compatible pair of masks, fill in all the possible combinations of row solutions. Check that the combined sub graph satisfies all the rules, notably the same digit in the region rule.
6. Now you can treat the combined solution set of the two rows kind of like a row still and go back to step 3 and repeat. Keep repeating until solved.

### Key Programming Challenges

- Figure out how to quickly create subgraphs from the main graph and to modify the graph with the masks.
- Saving potential solutions efficiently. Saving as binary maybe.
- Trying to keep things in memory as much as possible.
- Cleanly saving solutions so they can be loaded into memory efficiently. Saving by mask maybe. Do not accidentally overwrite file if it exists already. Ability to pause and resume finding solution.
