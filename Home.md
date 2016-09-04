# LLVM-Optimizations

## About the project:
A B.Tech project by Sana Damani and Mandar Shinde, completed in May, 2012.

## Register Promotion

### Problem
Memory accesses are generally expensive. However, because of HW register limitations and constraints such as global visibility, some variables must remain in main memory. This problem is exacerbated when such variables are accessed within loops. Register promotion is an optimization that temporarily moves live ranges residing in memory into registers for improved performance by reducing the number of memory accesses.

### Literature survey
We implemented a modified version of the loop tree based approach described in "A New Algorithm for Scalar Register Promotion Based on SSA Form" by A.V.S. Sastry, Roy D.C. Ju using a data flow analysis based approach to promotion.

### Algorithm
The algorithm performs a walk over the loop tree to move memory accesses towards successively outer loops. 

For each loop, we perform the following data flow analysis to discover and promote memory variables:

#### Data flow analysis:
1. Direction: forward

2. Data flow tuple: <variable, register>

3. Meet operation: union

4. Gen and Kill equations:

    When a new load or store is encountered, vr = load x or x = store vr, add <x, vr> to the Gen set of BB, and kill previous register mappings of x.

5. Data flow equations:

    IN(BB) = U(IN(predecessors of BB))

    OUT(BB) = (IN(BB) - KILL(BB)) U GEN(BB)

6. Transformation:

    When a memory access <x,vr> is found within a loop, copy it into the loop pre-header/post-tail.

    If, at the end of the analysis, x maps to multiple registers at the IN of a block, insert a phi node at the beginning of the block.

### Future improvements
The algorithm can be enhanced to work optimally in the presence of pointer dereferences and function calls with the use of alias analysis and inter-procedural analysis information.

## Register Allocation

### Problem
Register allocation is the problem of assigning a limited number of HW registers to a large number of program variables in an optimal manner. LLVM famously uses the greedy linear scan algorithm to solve this problem. We implemented the traditional graph coloring based allocation algorithm by Chaitin in order to compare practical difference in performance of the two methods.

### Test results
Results showed that LLVM's linear scan algorithm produces identical performance and runs faster than the basic graph coloring based approach for the programs tested.