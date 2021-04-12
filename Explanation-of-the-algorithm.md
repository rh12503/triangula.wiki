Triangula uses a modified genetic algorithm to triangulate images. The algorithm is very similar to an asexual genetic algorithm, but has an extra step at the end where all beneficial mutations found are combined. The process is relatively simple to understand, and is broken down into a few steps below. 

## Step 1: Creating a new generation
The algorithm starts off by populating the current generation with new members. At the beginning of each generation, there needs to be an old generation with fitnesses calculated. Firstly, a set number of members from the old generation with the highest fitnesses survive to the current generation with no mutations. The number is the algorithm's `cutoff` value, and these members that survive with no mutations are known as the base members. 

An equal number of spots are reserved at the end of the population for reasons explained during a later step. 

Then, the rest of the population is filled with copies of the base members. There is an equal number of copies for each base member. These copies are all mutated by randomly changing the coordinates of some points. The algorithm keeps track of all mutations made by adding each mutation to a data structure. 

## Step 2: Calculating fitnesses

