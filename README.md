# Complete Data Structures & Algorithms Study Guide
## From Beginner to Advanced - Professional DSA Preparation Blueprint

**Last Updated:** March 2026  
**Difficulty Level:** Beginner to Advanced  
**Target Audience:** Interview Preparation, Competitive Programming, System Design Foundation

---

## Table of Contents

1. [DSA Topic Hierarchy](#dsa-topic-hierarchy)
2. [Phase-Based Learning Path](#phase-based-learning-path)
3. [Patterns for Each Topic](#patterns-for-each-topic)
4. [Problem Recognition Guide](#problem-recognition-guide)
5. [Algorithm Templates & Syntax (C++)](#algorithm-templates--syntax-c)
6. [Step-by-Step Problem Solving Framework](#step-by-step-problem-solving-framework)
7. [LeetCode Practice Problems](#leetcode-practice-problems)
8. [Complete Learning Roadmap](#complete-learning-roadmap)
9. [Pattern-Based Study Plan (12 Weeks)](#pattern-based-study-plan-12-weeks)
10. [Daily Practice Schedule](#daily-practice-schedule)
11. [Advanced Topics Deep Dive](#advanced-topics-deep-dive)
12. [FAANG Interview Strategy](#faang-interview-strategy)

---

## 1. DSA Topic Hierarchy

### Complete Topic Tree (Learning Order)

```
PHASE 1: FOUNDATIONS (Weeks 1-2)
├── 1. Arrays & Strings
│   ├── Arrays
│   └── Strings
├── 2. Complexity Analysis
│   ├── Big O Analysis
│   └── Space-Time Tradeoffs
└── 3. Basic Operations
    └── Sorting & Searching

PHASE 2: LINEAR DATA STRUCTURES (Weeks 3-4)
├── 1. Linked Lists
│   ├── Singly Linked List
│   ├── Doubly Linked List
│   └── Circular Linked List
├── 2. Stacks
├── 3. Queues
│   ├── Simple Queue
│   ├── Circular Queue
│   ├── Priority Queue
│   └── Deque
└── 4. Hashing
    ├── Hash Tables
    ├── Hash Maps
    └── Collision Handling

PHASE 3: SEARCHING & SORTING (Weeks 5-6)
├── 1. Sorting Algorithms
│   ├── Bubble Sort
│   ├── Selection Sort
│   ├── Insertion Sort
│   ├── Merge Sort
│   ├── Quick Sort
│   ├── Heap Sort
│   └── Counting Sort
├── 2. Searching Algorithms
│   ├── Linear Search
│   └── Binary Search
└── 3. Binary Search Variants
    └── Search on Answer

PHASE 4: NON-LINEAR DATA STRUCTURES (Weeks 7-9)
├── 1. Trees
│   ├── Binary Tree Basics
│   ├── Binary Search Trees (BST)
│   ├── AVL Trees
│   ├── Red-Black Trees
│   ├── Heap (Min/Max)
│   ├── Trie
│   ├── Segment Tree
│   └── Fenwick Tree (Binary Indexed Tree)
└── 2. Graphs
    ├── Graph Representation
    ├── Graph Traversal (DFS, BFS)
    ├── Shortest Path Algorithms
    ├── Minimum Spanning Tree
    ├── Topological Sorting
    └── Advanced Graph Algorithms

PHASE 5: ADVANCED ALGORITHMS (Weeks 10-12)
├── 1. Recursion & Backtracking
│   ├── Basic Recursion
│   ├── Backtracking
│   └── NP-Complete Problems
├── 2. Dynamic Programming
│   ├── 1D DP
│   ├── 2D DP
│   ├── Tree DP
│   ├── Digit DP
│   └── Bitmask DP
├── 3. Greedy Algorithms
├── 4. Advanced Patterns
│   ├── Two Pointers
│   ├── Sliding Window
│   ├── Divide & Conquer
│   ├── Meet-in-the-Middle
│   └── Binary Lifting
└── 5. Advanced Graph Topics
    ├── Flow Networks
    ├── Bipartite Matching
    └── Strongly Connected Components

SPECIALIZED TOPICS (Time Permitting)
├── Geometry & Trigonometry
├── Number Theory
├── Matrix Problems
└── String Algorithms (KMP, Z-Algorithm, Suffix Arrays)
```

---

## 2. Phase-Based Learning Path

### Phase 1: Foundations (2 Weeks)
**Goal:** Understand basic data structures and complexity analysis

| Week | Topic | Concepts | Time |
|------|-------|----------|------|
| 1 | Arrays & Strings | Basic operations, 2D arrays, string manipulation | 5 hours |
| 1 | Big O Analysis | Time complexity, space complexity, cases | 3 hours |
| 2 | Basic Sorting | Bubble, insertion, selection sort | 4 hours |
| 2 | Review & Problems | Practice fundamentals | 4 hours |

### Phase 2: Linear Data Structures (2 Weeks)
**Goal:** Master lists, stacks, queues, and hashing

| Week | Topic | Key Areas | Time |
|------|-------|-----------|------|
| 3 | Linked Lists | Operations, reversal, cycle detection | 6 hours |
| 3 | Stacks & Queues | Implementation, applications, monotonic | 4 hours |
| 4 | Hashing | Hash maps, collision handling, two sum | 5 hours |
| 4 | Review & Problems | Medium difficulty practice | 5 hours |

### Phase 3: Searching & Sorting (2 Weeks)
**Goal:** Advanced sorting and binary search variants

| Week | Topic | Key Areas | Time |
|------|-------|-----------|------|
| 5 | Advanced Sorting | Merge, quick, heap sort, merge sort analysis | 5 hours |
| 5 | Binary Search | Patterns, search on answer, edge cases | 4 hours |
| 6 | Binary Search Variants | Search rotated array, find peak, etc. | 4 hours |
| 6 | Review & Problems | Hard problems | 5 hours |

### Phase 4: Trees & Graphs (3 Weeks)
**Goal:** Master hierarchical and network data structures

| Week | Topic | Key Areas | Time |
|------|-------|-----------|------|
| 7 | Binary Trees | Traversals, construction, properties | 5 hours |
| 7 | BST & Balanced Trees | BST operations, AVL, Red-Black | 4 hours |
| 8 | Heap & Trie | Heap operations, Trie construction | 5 hours |
| 8 | Graph Basics | Representation, DFS, BFS | 4 hours |
| 9 | Advanced Graphs | Shortest path, MST, topological sort | 6 hours |
| 9 | Review & Problems | Hard graph problems | 4 hours |

### Phase 5: Advanced Algorithms (3 Weeks)
**Goal:** Master DP, backtracking, greedy, and optimization

| Week | Topic | Key Areas | Time |
|------|-------|-----------|------|
| 10 | Recursion & Backtracking | Recursion tree, backtracking patterns | 5 hours |
| 10 | Dynamic Programming Basics | 1D DP, overlapping subproblems | 4 hours |
| 11 | Advanced DP | 2D DP, tree DP, digit DP | 5 hours |
| 11 | Greedy & Advanced Patterns | Greedy choice, two pointers, sliding window | 5 hours |
| 12 | Advanced Topics | Segment trees, Fenwick trees, bitmask DP | 6 hours |
| 12 | Final Review & Mock Interviews | Practice interviews, hardest problems | 4 hours |

---

## 3. Patterns for Each Topic

### Pattern Recognition Matrix

#### PHASE 1: ARRAYS & STRINGS

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **Prefix Sum** | Range queries, cumulative sums | "sum of subarray", "total sum" | O(n) preprocess | ⭐ |
| **Two Pointers** | Find pairs, merge arrays | "pair", "target", "two numbers" | O(n) | ⭐ |
| **Sliding Window** | Substring/subarray problems | "subarray", "substring", "max/min" | O(n) | ⭐⭐ |
| **Greedy (Arrays)** | Maximum/minimum value | "maximize", "minimize", "best choice" | O(n) | ⭐⭐ |
| **String Manipulation** | Parsing, transformation | "reverse", "palindrome", "anagram" | O(n) | ⭐ |

**Recognition Guide:**
- **Subarray sum:** Use prefix sum or Kadane's algorithm
- **Two numbers with target:** Two pointers on sorted array
- **Longest substring:** Sliding window with HashMap
- **Rotation problem:** Check multiple starting points or use math
- **Rearrangement:** Greedy approach or sorting

---

#### PHASE 2: LINKED LISTS

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **Slow-Fast Pointers** | Cycle detection, middle element | "cycle", "middle", "Nth node from end" | O(n) | ⭐⭐ |
| **Reversal** | Reverse segments, palindrome | "reverse", "palindrome", "group" | O(n) | ⭐⭐ |
| **Merge** | Combine lists, sorted merge | "merge", "combine", "sorted" | O(n+m) | ⭐⭐ |
| **Dummy Node Trick** | Avoid edge cases | "remove", "insert at head", "edge cases" | O(n) | ⭐ |
| **Multi-pointer** | Complex manipulations | "interweave", "rotate", "partition" | O(n) | ⭐⭐⭐ |

**How to Recognize:**
- **Cycle?** Always consider Floyd's algorithm (tortoise-hare)
- **Middle or K-th element?** Fast-slow pointer pattern
- **Reverse?** Iterative or recursive reversal
- **Merge/combine?** Use dummy node for cleaner code

---

#### PHASE 3: STACKS & QUEUES

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **Monotonic Stack** | Next/prev greater/smaller | "next greater", "largest rectangle", "trap" | O(n) | ⭐⭐ |
| **Stack for DFS** | Simulate recursion | "path", "all combinations", "backtrack" | O(n) | ⭐⭐ |
| **Queue for BFS** | Level-order traversal | "shortest path", "levels", "neighbor" | O(n) | ⭐⭐ |
| **Balanced Parentheses** | Validation, expression parsing | "valid", "parentheses", "brackets" | O(n) | ⭐ |
| **Deque** | Sliding window maximum | "sliding window", "max in window" | O(n) | ⭐⭐ |

**Problem Recognition:**
- **Next greater element?** Monotonic decreasing stack
- **Trapping water?** Monotonic stack or two pointers
- **Daily temperatures?** Monotonic stack (process in reverse)
- **Shortest path in grid?** BFS with queue

---

#### PHASE 4: HASHING

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **HashMap/Set** | Lookup, deduplication | "unique", "seen", "count", "first unique" | O(1) avg | ⭐ |
| **Two Sum Variant** | Find pairs with target | "sum", "complement", "pair" | O(n) | ⭐⭐ |
| **Anagram Detection** | Character frequency | "anagram", "permutation", "sorted" | O(n) | ⭐ |
| **LRU Cache** | Frequent access optimization | "cache", "recent", "access" | O(1) | ⭐⭐⭐ |
| **Group Anagrams** | Categorization | "group", "same characters" | O(n) | ⭐⭐ |

**Recognition Guide:**
- **Need quick lookup?** HashMap
- **Frequencies matter?** Use Counter/frequency array
- **Character-based problem?** Check sorted string or character count
- **Most frequent element?** HashMap + heap or bucket sort

---

#### PHASE 5: SORTING & SEARCHING

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **Binary Search** | Sorted array search | "sorted", "find", "search", "target" | O(log n) | ⭐⭐ |
| **Search on Answer** | Find boundary value | "minimum", "maximum", "feasible", "capacity" | O(log n) | ⭐⭐⭐ |
| **Merge Sort** | Counting inversions | "inverse", "merge count", "sort" | O(n log n) | ⭐⭐ |
| **Quick Select** | Find Kth element | "Kth smallest", "Kth largest" | O(n) avg | ⭐⭐⭐ |
| **Radix Sort** | Large numbers, strings | "digits", "bucket sort applicable" | O(nk) | ⭐⭐ |

**When to Use:**
- **Sorted array, find target?** Binary search
- **Rotated array?** Adjusted binary search
- **Find K largest?** Min-heap or quick select
- **Need to preserve order?** Merge sort
- **Almost all elements sorted?** Insertion sort

---

#### PHASE 6: TREES

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **DFS Traversal** | Recursive tree problems | "all paths", "sum", "count", "validate" | O(n) | ⭐⭐ |
| **BFS Level Order** | Level-by-level processing | "level", "zigzag", "vertical", "boundary" | O(n) | ⭐⭐ |
| **LCA (Lowest Common Ancestor)** | Find common ancestor | "ancestor", "parent", "common" | O(n) or O(log n) | ⭐⭐⭐ |
| **BST Properties** | Validation, insertion, search | "binary search tree", "valid", "inorder" | O(log n) avg | ⭐⭐ |
| **Tree DP** | Optimization on trees | "max path", "max sum", "count", "distance" | O(n) | ⭐⭐⭐ |
| **Segment Tree** | Range queries, point updates | "range sum", "range update", "query" | O(log n) | ⭐⭐⭐ |
| **Fenwick Tree** | Prefix sums, inversions | "inversion count", "cumulative", "update" | O(log n) | ⭐⭐⭐ |
| **Trie** | String prefix matching | "prefix", "autocomplete", "word search" | O(m) | ⭐⭐ |

**Recognition Clues:**
- **All paths/sums?** DFS with backtracking
- **Find specific node property?** Consider tree DP
- **Count inversions?** Merge sort or Fenwick tree
- **Range operations?** Segment tree or Fenwick tree
- **String prefix problem?** Trie data structure
- **Max path sum?** Tree DP with DFS

---

#### PHASE 7: GRAPHS

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **DFS** | Cycle detection, connected components | "connected", "cycle", "path", "component" | O(V+E) | ⭐⭐ |
| **BFS** | Shortest path (unweighted) | "shortest path", "level", "closest" | O(V+E) | ⭐⭐ |
| **Dijkstra** | Shortest path (weighted) | "shortest path", "weighted", "distance" | O((V+E) log V) | ⭐⭐⭐ |
| **Bellman-Ford** | Shortest path (negative weights) | "negative edge", "shortest path", "relax" | O(VE) | ⭐⭐⭐ |
| **Floyd-Warshall** | All-pairs shortest path | "all pairs", "transitive closure" | O(V³) | ⭐⭐⭐ |
| **Kruskal/Prim** | Minimum spanning tree | "MST", "minimum", "connect", "tree" | O(E log E) | ⭐⭐⭐ |
| **Topological Sort** | Directed acyclic graph ordering | "dependency", "course", "order", "schedule" | O(V+E) | ⭐⭐ |
| **Strongly Connected Components** | SCC detection | "cycle", "component", "strongly connected" | O(V+E) | ⭐⭐⭐ |
| **Bipartite Matching** | Maximum matching | "matching", "assignment", "pairs" | O(VE) | ⭐⭐⭐ |
| **Union-Find** | Connected components, cycle detection | "union", "find", "group", "component" | O(α(n)) | ⭐⭐ |

**How to Identify:**
- **Shortest path in grid/unweighted?** BFS
- **Shortest path with weights?** Dijkstra
- **Negative weights allowed?** Bellman-Ford or Floyd-Warshall
- **Connected components?** DFS/BFS or Union-Find
- **Cycle detection?** DFS or Union-Find
- **Ordering with dependencies?** Topological sort
- **Connect all nodes with min cost?** MST (Kruskal/Prim)

---

#### PHASE 8: RECURSION & BACKTRACKING

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **Permutations** | Generate all arrangements | "permutation", "arrangement", "order" | O(n!) | ⭐⭐ |
| **Combinations** | Select k from n | "combination", "select", "subset", "k elements" | O(2^n) | ⭐⭐ |
| **Subset Generation** | All subsets | "subset", "power set", "all combinations" | O(2^n) | ⭐⭐ |
| **N-Queens** | Constraint satisfaction | "position", "conflict", "place", "constraint" | O(n!) | ⭐⭐⭐ |
| **Sudoku Solver** | Constraint satisfaction | "fill", "valid", "constraint", "puzzle" | O(9^m) | ⭐⭐⭐ |
| **Letter Combinations** | Phone keypad, sequences | "combination", "keypad", "sequence" | O(4^n) | ⭐⭐ |
| **Palindrome Partitions** | Segment problems | "partition", "palindrome", "split" | O(2^n) | ⭐⭐⭐ |
| **Word Search** | Grid search with backtracking | "search", "grid", "exist", "path" | O(n×m×4^l) | ⭐⭐⭐ |

**Recognition Indicators:**
- **Generate all possibilities?** Backtracking with recursion
- **Permutation/combination?** Use index tracking or remaining elements
- **Need to undo choices?** Backtracking template
- **Constraint satisfaction?** Check validity before recursing deeper
- **Grid exploration?** DFS with backtracking, mark visited

---

#### PHASE 9: DYNAMIC PROGRAMMING

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **1D DP (Linear)** | Sequential decisions | "best choice", "step", "previous state" | O(n) | ⭐⭐ |
| **2D DP (Paths)** | Grid/string problems | "path", "ways", "matrix", "string match" | O(n×m) | ⭐⭐⭐ |
| **Knapsack Variants** | Resource allocation | "capacity", "weight", "value", "selection" | O(n×w) | ⭐⭐⭐ |
| **Coin Change** | Minimum coins, ways | "coins", "amount", "minimum", "ways" | O(n×m) | ⭐⭐ |
| **LCS/Edit Distance** | String comparison | "longest common", "edit", "distance", "similar" | O(n×m) | ⭐⭐⭐ |
| **Tree DP** | Optimal tree properties | "max path", "max sum", "tree", "subtree" | O(n) | ⭐⭐⭐ |
| **Digit DP** | Constrained numbers | "digit", "number", "count", "limit" | O(log n × 10) | ⭐⭐⭐⭐ |
| **Bitmask DP** | Subset problems | "submask", "set", "bit", "state" | O(2^n × n) | ⭐⭐⭐⭐ |
| **Interval DP** | Merge/split problems | "interval", "matrix chain", "burst", "merge" | O(n³) | ⭐⭐⭐ |
| **Game Theory DP** | Minimax, game states | "game", "win", "lose", "optimal play" | O(n×m) | ⭐⭐⭐⭐ |

**DP Recognition Checklist:**
- ✓ Can break into overlapping subproblems?
- ✓ Optimal substructure property?
- ✓ Same computation repeated multiple times?
- ✓ Can memoize results?
- ✓ Can build bottom-up?

If YES to all: Use DP!

---

#### PHASE 10: GREEDY ALGORITHMS

| Pattern | Use Case | Keywords | Complexity | Difficulty |
|---------|----------|----------|-----------|------------|
| **Activity Selection** | Maximum non-overlapping events | "select", "schedule", "non-overlapping", "maximum" | O(n log n) | ⭐⭐ |
| **Fractional Knapsack** | Optimal selection by ratio | "ratio", "fraction", "best", "maximize" | O(n log n) | ⭐⭐ |
| **Huffman Coding** | Optimal prefix codes | "encoding", "frequency", "tree", "optimal" | O(n log n) | ⭐⭐⭐ |
| **Jump Game** | Reach destination | "jump", "reach", "steps", "maximum" | O(n) | ⭐⭐ |
| **Gas Station** | Circular problem | "start", "fuel", "circular", "gas" | O(n) | ⭐⭐⭐ |
| **Interval Scheduling** | Merge/cover intervals | "interval", "merge", "cover", "points" | O(n log n) | ⭐⭐ |
| **Candy Distribution** | Greedy assignment | "assign", "minimum", "constraint", "greedy" | O(n) | ⭐⭐⭐ |

**Greedy Choice Property:**
- Make locally optimal choice
- Hope it leads to global optimum
- **Proof required!** Unlike DP, not all greedy works

---

### Advanced Pattern Topics

#### TWO POINTERS
```
Use Cases:
- Sorted array pairs
- Array reversal
- Partition (quick sort)
- Sliding window with two pointers
- Intersection of two sorted arrays
```

#### SLIDING WINDOW
```
Fixed Size Window:
- Average of subarrays
- Max/min in window

Variable Size Window:
- Longest substring without repeating
- Minimum window substring
- Longest substring with k distinct
```

#### DIVIDE & CONQUER
```
Pattern:
1. Divide problem into subproblems
2. Conquer subproblems recursively
3. Combine solutions

Examples:
- Merge sort
- Quick sort
- Closest pair of points
- Binary search
```

#### MEET-IN-THE-MIDDLE
```
Technique:
- Split problem into two halves
- Solve each half independently
- Combine results

Time: O(2^(n/2) log 2^(n/2)) instead of O(2^n)
Use: 4-sum problems, subset sum variants
```

---

## 4. Problem Recognition Guide

### Decision Tree for Algorithm Selection

```
START
  ↓
[Question: What type of problem?]
  ├─→ SEARCH/LOOKUP?
  │     ├─→ Sorted array? → Binary Search
  │     ├─→ Find pair with target? → Hash/Two Pointers
  │     └─→ Find element with property? → Linear Search/Hash
  │
  ├─→ SORT?
  │     ├─→ Small array (< 50 elements)? → Insertion Sort
  │     ├─→ Need stability? → Merge Sort
  │     ├─→ In-place optimal? → Quick Sort
  │     ├─→ Find Kth? → Quick Select
  │     └─→ Non-comparative? → Radix Sort
  │
  ├─→ SUBSTRING/SUBARRAY?
  │     ├─→ Fixed size window? → Sliding Window
  │     ├─→ Variable size? → Sliding Window + HashMap
  │     ├─→ Prefix operations? → Prefix Sum
  │     └─→ Optimize subarray? → Kadane's Algorithm
  │
  ├─→ LINKED LIST?
  │     ├─→ Cycle detection? → Floyd's Algorithm
  │     ├─→ Find middle? → Slow-Fast Pointer
  │     ├─→ Reverse? → Iterative Reversal
  │     └─→ Merge lists? → Dummy Node + Merge
  │
  ├─→ TREE?
  │     ├─→ Need all paths? → DFS Backtracking
  │     ├─→ Level-wise? → BFS
  │     ├─→ Validation? → Recursion with constraints
  │     ├─→ Path optimization? → Tree DP
  │     ├─→ Range queries? → Segment Tree
  │     ├─→ Prefix sum? → Fenwick Tree
  │     ├─→ String prefix? → Trie
  │     └─→ LCA? → LCA with parent pointers or DFS
  │
  ├─→ GRAPH?
  │     ├─→ Shortest path (unweighted)? → BFS
  │     ├─→ Shortest path (weighted)? → Dijkstra
  │     ├─→ Negative weights? → Bellman-Ford
  │     ├─→ All pairs? → Floyd-Warshall
  │     ├─→ Connected components? → DFS/BFS or Union-Find
  │     ├─→ Cycle detection? → DFS or Union-Find
  │     ├─→ DAG ordering? → Topological Sort
  │     ├─→ MST? → Kruskal or Prim
  │     ├─→ Strongly connected? → Tarjan/Kosaraju
  │     ├─→ Matching? → Hungarian Algorithm
  │     └─→ Flow? → Ford-Fulkerson
  │
  ├─→ OPTIMIZATION?
  │     ├─→ Multiple choices, maximize/minimize? → Dynamic Programming
  │     ├─→ Overlapping subproblems? → Memoization
  │     ├─→ Activity selection? → Greedy Algorithm
  │     └─→ Constraint satisfaction? → Backtracking
  │
  └─→ COMBINATORIAL?
        ├─→ All permutations? → Recursive backtracking
        ├─→ All combinations? → Recursive backtracking
        ├─→ All subsets? → Bit manipulation or recursion
        └─→ N-Queens/Sudoku? → Backtracking with constraints
```

### Keyword-to-Pattern Mapping

| Problem Keywords | Likely Pattern | Algorithm |
|------------------|----------------|-----------|
| "first", "count", "find" | Hash/Lookup | HashMap, HashSet |
| "unique", "duplicate", "appear once" | Frequency tracking | Hash counting, XOR |
| "subarray", "substring", "contiguous" | Sliding window/Prefix sum | Two pointers, DP |
| "maximum", "minimum", "best" | Optimization | Greedy, DP |
| "pair", "two numbers", "target" | Two pointers/Hash | Two pointers, Hash |
| "sorted", "search" | Binary search | Binary search |
| "rotated", "shift" | Adjusted binary search | Modified binary search |
| "path", "route", "way" | Graph/Tree traversal | DFS, BFS, Dijkstra |
| "cycle", "loop", "circular" | Cycle detection | DFS, Floyd, Union-Find |
| "connected", "component", "group" | Graph connectivity | DFS/BFS, Union-Find |
| "permutation", "arrangement" | Backtracking | Recursive backtracking |
| "combination", "select", "choose" | Backtracking | Recursive backtracking |
| "subset", "power set", "all possible" | Backtracking/Bit | Recursion, bitmask |
| "palindrome", "reverse", "mirror" | String/DP | Two pointers, DP |
| "longest", "shortest", "optimum" | DP | Dynamic programming |
| "knapsack", "capacity", "weight" | DP | Knapsack DP |
| "coin", "change", "minimum coins" | DP | Coin change DP |
| "climbing", "steps", "jump" | DP | 1D DP |
| "matrix", "grid", "2D" | 2D DP/BFS | 2D DP, BFS |
| "tree", "node", "parent" | Tree/Graph | DFS, BFS, Tree DP |
| "ancestor", "descendant", "parent" | Tree algorithms | LCA, DFS |
| "game", "turn", "win/lose" | Game theory DP | Minimax DP |
| "schedule", "order", "dependency" | Topological sort | Topo sort, DAG |
| "distance", "reachable", "neighbors" | Graph search | BFS, Dijkstra |

### Red Flags for Algorithm Selection

| Red Flag | What It Means | Solution |
|----------|---------------|----------|
| "very large n (> 10^6)" | Need efficient algorithm | Binary search, O(n), O(n log n) |
| "negative weights in graph" | Dijkstra won't work | Bellman-Ford, Floyd-Warshall |
| "all pairs shortest path" | Pairwise computation needed | Floyd-Warshall |
| "connected components" | Need grouping | DFS/BFS, Union-Find |
| "must preserve order" | Sorting stability matters | Merge sort, insertion sort |
| "find Kth smallest" | Partial sorting needed | Quick select, min-heap |
| "prefix operations" | Prefix sum optimization | Prefix sum array |
| "counting inversions" | Order-dependent problem | Merge sort, Fenwick tree |
| "power of 2, bits" | Bit manipulation possible | XOR, bit DP |
| "grid/matrix problem" | 2D DP or BFS often works | 2D DP, BFS, DFS |
| "tree path problem" | Tree DP likely | Post-order DFS, tree DP |
| "string matching" | Pattern matching algorithm | KMP, Boyer-Moore, Trie |

---

## 5. Algorithm Templates & Syntax (C++)

### Template 1: Binary Search

```cpp
// Basic Binary Search (find exact element)
int binarySearch(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;  // Prevent overflow
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;  // Search right half
        } else {
            right = mid - 1;  // Search left half
        }
    }
    
    return -1;  // Not found
}

// Binary Search on Answer (find boundary)
bool canPlace(int mid, const vector<int>& arr) {
    // Problem-specific validation logic
    return true;
}

int binarySearchOnAnswer(vector<int>& arr, int n) {
    int left = 0, right = 1e9;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (canPlace(mid, arr)) {
            result = mid;  // Valid, try larger
            left = mid + 1;
        } else {
            right = mid - 1;  // Invalid, try smaller
        }
    }
    
    return result;
}

// Find First Occurrence
int findFirst(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            result = mid;
            right = mid - 1;  // Keep searching left
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}

// Find Last Occurrence
int findLast(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            result = mid;
            left = mid + 1;  // Keep searching right
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}
```

### Template 2: Two Pointers

```cpp
// Two Pointers (Sorted Array, Find Pair)
pair<int, int> twoSum(vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    
    while (left < right) {
        int sum = arr[left] + arr[right];
        
        if (sum == target) {
            return {arr[left], arr[right]};
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }
    
    return {-1, -1};
}

// Reverse Array
void reverseArray(vector<int>& arr) {
    int left = 0, right = arr.size() - 1;
    
    while (left < right) {
        swap(arr[left], arr[right]);
        left++;
        right--;
    }
}

// Partition (Quick Sort Helper)
int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    
    swap(arr[i + 1], arr[high]);
    return i + 1;
}
```

### Template 3: Sliding Window

```cpp
// Variable Size Sliding Window
int longestSubstringWithoutRepeating(string s) {
    unordered_map<char, int> charIndex;
    int left = 0;
    int maxLength = 0;
    
    for (int right = 0; right < s.length(); right++) {
        if (charIndex.find(s[right]) != charIndex.end()) {
            left = max(left, charIndex[s[right]] + 1);
        }
        
        charIndex[s[right]] = right;
        maxLength = max(maxLength, right - left + 1);
    }
    
    return maxLength;
}

// Fixed Size Sliding Window
vector<int> slidingWindowMaximum(vector<int>& nums, int k) {
    vector<int> result;
    deque<int> dq;  // Stores indices of useful elements
    
    for (int i = 0; i < nums.size(); i++) {
        // Remove elements outside window
        while (!dq.empty() && dq.front() <= i - k) {
            dq.pop_front();
        }
        
        // Remove smaller elements
        while (!dq.empty() && nums[dq.back()] < nums[i]) {
            dq.pop_back();
        }
        
        dq.push_back(i);
        
        if (i >= k - 1) {
            result.push_back(nums[dq.front()]);
        }
    }
    
    return result;
}

// Minimum Window Substring
string minWindowSubstring(string s, string t) {
    if (t.length() > s.length()) return "";
    
    unordered_map<char, int> targetCount, windowCount;
    for (char c : t) {
        targetCount[c]++;
    }
    
    int required = targetCount.size();
    int formed = 0;
    int left = 0;
    int minLen = INT_MAX;
    int minLeft = 0;
    
    for (int right = 0; right < s.length(); right++) {
        char c = s[right];
        windowCount[c]++;
        
        if (targetCount.count(c) && windowCount[c] == targetCount[c]) {
            formed++;
        }
        
        while (formed == required && left <= right) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minLeft = left;
            }
            
            char leftChar = s[left];
            windowCount[leftChar]--;
            
            if (targetCount.count(leftChar) && windowCount[leftChar] < targetCount[leftChar]) {
                formed--;
            }
            
            left++;
        }
    }
    
    return minLen == INT_MAX ? "" : s.substr(minLeft, minLen);
}
```

### Template 4: Prefix Sum

```cpp
// Build Prefix Sum Array
vector<int> buildPrefixSum(vector<int>& arr) {
    vector<int> prefix(arr.size() + 1, 0);
    
    for (int i = 1; i <= arr.size(); i++) {
        prefix[i] = prefix[i - 1] + arr[i - 1];
    }
    
    return prefix;
}

// Query Range Sum
int getRangeSum(vector<int>& prefix, int left, int right) {
    // left and right are 0-indexed
    return prefix[right + 1] - prefix[left];
}

// 2D Prefix Sum
class PrefixSum2D {
    vector<vector<int>> prefix;
    
public:
    PrefixSum2D(vector<vector<int>>& matrix) {
        int rows = matrix.size();
        int cols = matrix[0].size();
        prefix.assign(rows + 1, vector<int>(cols + 1, 0));
        
        for (int i = 1; i <= rows; i++) {
            for (int j = 1; j <= cols; j++) {
                prefix[i][j] = matrix[i-1][j-1] + prefix[i-1][j] + 
                               prefix[i][j-1] - prefix[i-1][j-1];
            }
        }
    }
    
    int sumRegion(int row1, int col1, int row2, int col2) {
        return prefix[row2+1][col2+1] - prefix[row1][col2+1] - 
               prefix[row2+1][col1] + prefix[row1][col1];
    }
};
```

### Template 5: Merge Sort

```cpp
void merge(vector<int>& arr, int left, int mid, int right) {
    vector<int> temp(right - left + 1);
    int i = left, j = mid + 1, k = 0;
    
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) {
            temp[k++] = arr[i++];
        } else {
            temp[k++] = arr[j++];
        }
    }
    
    while (i <= mid) {
        temp[k++] = arr[i++];
    }
    
    while (j <= right) {
        temp[k++] = arr[j++];
    }
    
    for (int i = 0; i < temp.size(); i++) {
        arr[left + i] = temp[i];
    }
}

void mergeSort(vector<int>& arr, int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }
}
```

### Template 6: Quick Sort

```cpp
int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    
    swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(vector<int>& arr, int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

// Quick Select (Find Kth Element)
int quickSelect(vector<int>& arr, int low, int high, int k) {
    if (low == high) {
        return arr[low];
    }
    
    int pi = partition(arr, low, high);
    
    if (k == pi) {
        return arr[k];
    } else if (k < pi) {
        return quickSelect(arr, low, pi - 1, k);
    } else {
        return quickSelect(arr, pi + 1, high, k);
    }
}

// Find Kth Smallest (0-indexed)
int findKthSmallest(vector<int>& arr, int k) {
    return quickSelect(arr, 0, arr.size() - 1, k - 1);
}
```

### Template 7: DFS (Recursion)

```cpp
// DFS - All Paths
void dfsAllPaths(int node, vector<vector<int>>& graph, vector<int>& path, 
                 vector<vector<int>>& result) {
    if (node == graph.size() - 1) {
        result.push_back(path);
        return;
    }
    
    for (int neighbor : graph[node]) {
        path.push_back(neighbor);
        dfsAllPaths(neighbor, graph, path, result);
        path.pop_back();  // Backtrack
    }
}

// DFS - Tree Traversal
void dfsTree(TreeNode* node, vector<int>& result) {
    if (!node) return;
    
    // Pre-order
    result.push_back(node->val);
    
    dfsTree(node->left, result);
    dfsTree(node->right, result);
}

// DFS - Stack-based (Iterative)
void dfsIterative(int start, vector<vector<int>>& graph) {
    stack<int> st;
    vector<bool> visited(graph.size(), false);
    
    st.push(start);
    visited[start] = true;
    
    while (!st.empty()) {
        int node = st.top();
        st.pop();
        
        cout << node << " ";
        
        for (int neighbor : graph[node]) {
            if (!visited[neighbor]) {
                st.push(neighbor);
                visited[neighbor] = true;
            }
        }
    }
}
```

### Template 8: BFS (Queue)

```cpp
// BFS - Shortest Path
int bfsShortestPath(vector<vector<int>>& graph, int start, int end) {
    int n = graph.size();
    vector<int> distance(n, -1);
    queue<int> q;
    
    q.push(start);
    distance[start] = 0;
    
    while (!q.empty()) {
        int node = q.front();
        q.pop();
        
        if (node == end) {
            return distance[end];
        }
        
        for (int neighbor : graph[node]) {
            if (distance[neighbor] == -1) {
                distance[neighbor] = distance[node] + 1;
                q.push(neighbor);
            }
        }
    }
    
    return -1;  // Not reachable
}

// BFS - Level Order Traversal
vector<vector<int>> levelOrderTraversal(TreeNode* root) {
    vector<vector<int>> result;
    if (!root) return result;
    
    queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        int levelSize = q.size();
        vector<int> currentLevel;
        
        for (int i = 0; i < levelSize; i++) {
            TreeNode* node = q.front();
            q.pop();
            currentLevel.push_back(node->val);
            
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        
        result.push_back(currentLevel);
    }
    
    return result;
}
```

### Template 9: Backtracking

```cpp
// Permutations
void permute(vector<int>& nums, int start, vector<vector<int>>& result) {
    if (start == nums.size()) {
        result.push_back(nums);
        return;
    }
    
    for (int i = start; i < nums.size(); i++) {
        swap(nums[start], nums[i]);
        permute(nums, start + 1, result);
        swap(nums[start], nums[i]);  // Backtrack
    }
}

// Combinations
void combine(int n, int k, int start, vector<int>& current, 
             vector<vector<int>>& result) {
    if (current.size() == k) {
        result.push_back(current);
        return;
    }
    
    for (int i = start; i <= n; i++) {
        current.push_back(i);
        combine(n, k, i + 1, current, result);
        current.pop_back();  // Backtrack
    }
}

// Subsets
void subsets(vector<int>& nums, int index, vector<int>& current, 
             vector<vector<int>>& result) {
    result.push_back(current);
    
    for (int i = index; i < nums.size(); i++) {
        current.push_back(nums[i]);
        subsets(nums, i + 1, current, result);
        current.pop_back();  // Backtrack
    }
}

// N-Queens
void solveNQueens(int n, int row, vector<vector<int>>& board, 
                  vector<vector<vector<int>>>& result) {
    if (row == n) {
        result.push_back(board);
        return;
    }
    
    for (int col = 0; col < n; col++) {
        if (isSafe(board, row, col)) {
            board[row][col] = 1;
            solveNQueens(n, row + 1, board, result);
            board[row][col] = 0;  // Backtrack
        }
    }
}
```

### Template 10: Dynamic Programming (1D)

```cpp
// Climbing Stairs
int climbStairs(int n) {
    if (n <= 1) return n;
    
    vector<int> dp(n + 1);
    dp[0] = 1;  // One way to stay at ground
    dp[1] = 1;  // One way to reach step 1
    
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    
    return dp[n];
}

// House Robber
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 0) return 0;
    if (n == 1) return nums[0];
    
    vector<int> dp(n);
    dp[0] = nums[0];
    dp[1] = max(nums[0], nums[1]);
    
    for (int i = 2; i < n; i++) {
        dp[i] = max(nums[i] + dp[i - 2], dp[i - 1]);
    }
    
    return dp[n - 1];
}

// Coin Change (Minimum Coins)
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;
    
    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i && dp[i - coin] != INT_MAX) {
                dp[i] = min(dp[i], dp[i - coin] + 1);
            }
        }
    }
    
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}
```

### Template 11: Dynamic Programming (2D)

```cpp
// Unique Paths (Grid)
int uniquePaths(int m, int n) {
    vector<vector<int>> dp(m, vector<int>(n, 1));
    
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
        }
    }
    
    return dp[m - 1][n - 1];
}

// Longest Common Subsequence
int lcs(string a, string b) {
    int m = a.length(), n = b.length();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (a[i - 1] == b[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    
    return dp[m][n];
}

// Edit Distance
int editDistance(string word1, string word2) {
    int m = word1.length(), n = word2.length();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1));
    
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]});
            }
        }
    }
    
    return dp[m][n];
}

// Knapsack Problem
int knapsack(vector<int>& weights, vector<int>& values, int capacity) {
    int n = weights.size();
    vector<vector<int>> dp(n + 1, vector<int>(capacity + 1, 0));
    
    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= capacity; w++) {
            if (weights[i - 1] <= w) {
                dp[i][w] = max(
                    values[i - 1] + dp[i - 1][w - weights[i - 1]],
                    dp[i - 1][w]
                );
            } else {
                dp[i][w] = dp[i - 1][w];
            }
        }
    }
    
    return dp[n][capacity];
}
```

### Template 12: Monotonic Stack

```cpp
// Next Greater Element
vector<int> nextGreaterElement(vector<int>& nums) {
    int n = nums.size();
    vector<int> result(n, -1);
    stack<int> st;  // Store indices
    
    for (int i = n - 1; i >= 0; i--) {
        while (!st.empty() && nums[st.top()] <= nums[i]) {
            st.pop();
        }
        
        if (!st.empty()) {
            result[i] = nums[st.top()];
        }
        
        st.push(i);
    }
    
    return result;
}

// Largest Rectangle in Histogram
int largestRectangleArea(vector<int>& heights) {
    stack<int> st;
    int maxArea = 0;
    int n = heights.size();
    
    for (int i = 0; i < n; i++) {
        while (!st.empty() && heights[st.top()] > heights[i]) {
            int h = heights[st.top()];
            st.pop();
            int w = st.empty() ? i : i - st.top() - 1;
            maxArea = max(maxArea, h * w);
        }
        st.push(i);
    }
    
    while (!st.empty()) {
        int h = heights[st.top()];
        st.pop();
        int w = st.empty() ? n : n - st.top() - 1;
        maxArea = max(maxArea, h * w);
    }
    
    return maxArea;
}
```

### Template 13: Union-Find (Disjoint Set Union)

```cpp
class UnionFind {
public:
    vector<int> parent, rank;
    
    UnionFind(int n) {
        parent.resize(n);
        rank.resize(n, 0);
        
        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }
    
    // Find with path compression
    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    }
    
    // Union by rank
    bool unite(int x, int y) {
        int px = find(x);
        int py = find(y);
        
        if (px == py) return false;
        
        if (rank[px] < rank[py]) {
            parent[px] = py;
        } else if (rank[px] > rank[py]) {
            parent[py] = px;
        } else {
            parent[py] = px;
            rank[px]++;
        }
        
        return true;
    }
    
    // Check if connected
    bool isConnected(int x, int y) {
        return find(x) == find(y);
    }
};
```

### Template 14: Dijkstra's Algorithm

```cpp
int dijkstra(vector<vector<pair<int, int>>>& graph, int start, int end) {
    int n = graph.size();
    vector<int> dist(n, INT_MAX);
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> pq;
    
    dist[start] = 0;
    pq.push({0, start});
    
    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        
        if (d > dist[u]) continue;
        
        for (auto [v, w] : graph[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }
    
    return dist[end] == INT_MAX ? -1 : dist[end];
}
```

### Template 15: Segment Tree

```cpp
class SegmentTree {
private:
    vector<int> tree;
    int n;
    
    void build(vector<int>& arr, int node, int start, int end) {
        if (start == end) {
            tree[node] = arr[start];
        } else {
            int mid = (start + end) / 2;
            build(arr, 2*node, start, mid);
            build(arr, 2*node+1, mid+1, end);
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }
    
    void updateHelper(int node, int start, int end, int idx, int val) {
        if (start == end) {
            tree[node] = val;
        } else {
            int mid = (start + end) / 2;
            if (idx <= mid) {
                updateHelper(2*node, start, mid, idx, val);
            } else {
                updateHelper(2*node+1, mid+1, end, idx, val);
            }
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }
    
    int queryHelper(int node, int start, int end, int l, int r) {
        if (r < start || end < l) {
            return 0;
        }
        
        if (l <= start && end <= r) {
            return tree[node];
        }
        
        int mid = (start + end) / 2;
        return queryHelper(2*node, start, mid, l, r) + 
               queryHelper(2*node+1, mid+1, end, l, r);
    }
    
public:
    SegmentTree(vector<int>& arr) {
        n = arr.size();
        tree.resize(4 * n);
        build(arr, 1, 0, n - 1);
    }
    
    void update(int idx, int val) {
        updateHelper(1, 0, n - 1, idx, val);
    }
    
    int query(int l, int r) {
        return queryHelper(1, 0, n - 1, l, r);
    }
};
```

---

## 6. Step-by-Step Problem Solving Framework

### Interview Problem-Solving Approach

#### Step 1: Understand the Problem (5 minutes)
```
Checklist:
☐ Read problem carefully 2-3 times
☐ Identify input and output
☐ List constraints (important!)
☐ Clarify edge cases
☐ Ask for examples
☐ Confirm time/space requirements

Questions to Ask:
- What are the input ranges?
- Are there negative numbers?
- Is the input sorted?
- Can there be duplicates?
- What's the output format?
- Are there any special constraints?
```

#### Step 2: Examples & Patterns (2-3 minutes)
```
☐ Write down 2-3 examples (small, medium, edge)
☐ Work through examples manually
☐ Identify obvious patterns
☐ Note what's being asked: max, min, count, path, etc.
☐ Match to known patterns
```

#### Step 3: Brute Force Solution (3-5 minutes)
```
☐ Think of the naive/obvious approach
☐ Don't optimize yet!
☐ Write pseudocode or code
☐ Verify with examples
☐ Calculate time/space complexity

Example:
- For "find pair with target": Try all pairs O(n²)
- For "longest substring": Try all substrings O(n³)
- For "all paths": Recursion/backtracking O(exponential)
```

#### Step 4: Analyze & Optimize (5-10 minutes)
```
☐ What's the bottleneck in brute force?
☐ Can you use a data structure? (Hash, Heap, etc.)
☐ Can you use a pattern? (Two pointers, DP, Binary Search, etc.)
☐ Can you reduce passes through data?
☐ Can you precompute something?

Optimization Techniques:
- Hash: O(n²) → O(n)
- Two Pointers: O(n²) → O(n)
- Sorting: O(n²) → O(n log n)
- Binary Search: O(n) → O(log n)
- DP: Exponential → Polynomial
- Greedy: Multiple paths → Single best choice
```

#### Step 5: Code Implementation (5-10 minutes)
```
☐ Write clean, readable code
☐ Handle edge cases (empty, single element, etc.)
☐ Include comments for complex parts
☐ Test on provided examples
☐ Trace through code mentally
```

#### Step 6: Test & Debug (3-5 minutes)
```
☐ Test with all examples
☐ Test with edge cases (empty, single, large)
☐ Check for off-by-one errors
☐ Verify array indices
☐ Check null/undefined handling
☐ Run through once more if time permits
```

#### Step 7: Complexity Analysis (2-3 minutes)
```
☐ State time complexity clearly
☐ State space complexity clearly
☐ Explain why this complexity
☐ If interviewer asks for better: repeat step 4
```

### Example Walkthrough: "Two Sum" Problem

**Problem:** Given array of integers and target, find two numbers that add to target.

**Step 1: Understand**
```
Input: [2, 7, 11, 15], target = 9
Output: [0, 1] (indices) or [2, 7] (values)
Constraints: -10^9 to 10^9, 2 <= n <= 10^4
Edge cases: Empty array, single element, no solution
```

**Step 2: Examples**
```
[2, 7, 11, 15], 9 → 2 + 7 = 9 ✓
[1, 2, 3], 7 → No pair
[1, 1], 2 → 1 + 1 = 2 ✓
```

**Step 3: Brute Force**
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    for (int i = 0; i < nums.size(); i++) {
        for (int j = i + 1; j < nums.size(); j++) {
            if (nums[i] + nums[j] == target) {
                return {i, j};
            }
        }
    }
    return {};
}
// Time: O(n²), Space: O(1)
```

**Step 4: Optimize**
```
Insight: For each number x, I need (target - x).
Can I look up (target - x) quickly? Yes, with HashMap!
Use HashMap to store value → index mapping.
```

**Step 5: Optimized Code**
```cpp
vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> seen;
    
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        
        if (seen.count(complement)) {
            return {seen[complement], i};
        }
        
        seen[nums[i]] = i;
    }
    
    return {};
}
// Time: O(n), Space: O(n)
```

**Step 6: Test**
```
[2, 7, 11, 15], 9:
  i=0: complement=7, seen={}, add 2→0, seen={2:0}
  i=1: complement=2, seen has 2! Return [0,1] ✓

Edge cases: ✓ (empty: no loop, single: no solution, duplicates: works)
```

**Step 7: Complexity**
```
Time: O(n) - single pass with O(1) lookup
Space: O(n) - HashMap size
```

---

## 7. LeetCode Practice Problems

### PHASE 1: ARRAYS & STRINGS

#### Pattern: Prefix Sum & Range Queries
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Range Sum Query - Immutable | Easy | Prefix sum | #303 |
| Contiguous Array | Medium | Prefix sum + hash | #525 |
| Subarray Sum Equals K | Medium | Prefix sum + hash | #560 |
| Maximum Size Subarray Sum Equals k | Hard | Prefix sum + hash | #325 |
| Product of Array Except Self | Medium | Prefix/suffix product | #238 |

#### Pattern: Two Pointers
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Two Sum | Easy | Hash/two pointers | #1 |
| Valid Palindrome | Easy | Two pointers | #125 |
| Two Sum II - Sorted Input | Easy | Two pointers | #167 |
| 3Sum | Medium | Sorted + two pointers | #15 |
| Container With Most Water | Medium | Two pointers | #11 |

#### Pattern: Sliding Window
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Longest Substring Without Repeating | Medium | Sliding window | #3 |
| Minimum Window Substring | Hard | Sliding window | #76 |
| Longest Substring with At Most K Distinct | Medium | Sliding window | #340 |
| Sliding Window Maximum | Hard | Monotonic deque | #239 |
| Permutation in String | Medium | Sliding window | #567 |

#### Pattern: String Manipulation
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Valid Palindrome | Easy | Two pointers | #125 |
| Reverse String | Easy | Two pointers | #344 |
| Rotated String | Easy | String matching | #796 |
| Group Anagrams | Medium | Hash + sort | #49 |
| Longest Repeating Character Replacement | Medium | Sliding window | #424 |

#### Pattern: Greedy (Arrays)
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Best Time to Buy and Sell Stock | Easy | One pass | #121 |
| Jump Game | Medium | Greedy | #55 |
| Gas Station | Medium | Greedy logic | #134 |
| Candy | Hard | Two pass greedy | #135 |
| Trapping Rain Water | Hard | Two pointers/stack | #42 |

---

### PHASE 2: LINKED LISTS

#### Pattern: Slow-Fast Pointers
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Linked List Cycle | Easy | Floyd's algorithm | #141 |
| Linked List Cycle II | Medium | Floyd's algorithm | #142 |
| Middle of Linked List | Easy | Slow-fast pointer | #876 |
| Remove Nth Node From End | Medium | Dummy node + two pointer | #19 |
| Palindrome Linked List | Easy | Slow-fast + reverse | #234 |

#### Pattern: Reversal
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Reverse Linked List | Easy | Iterative reversal | #206 |
| Reverse Linked List II | Medium | Partial reversal | #92 |
| Reverse Nodes in K-Group | Hard | Group reversal | #25 |
| Swap Nodes in Pairs | Medium | Swap pointers | #24 |
| Reorder List | Medium | Reverse + merge | #143 |

#### Pattern: Merge & Combine
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Merge Two Sorted Lists | Easy | Two pointer merge | #21 |
| Merge K Sorted Lists | Hard | Priority queue | #23 |
| Intersection of Two Linked Lists | Easy | Two pointer | #160 |
| Add Two Numbers | Medium | Carry over | #2 |
| Add Two Numbers II | Medium | Carry over + reverse | #445 |

#### Pattern: Multi-pointer & Complex
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Sort List | Medium | Merge sort on linked list | #148 |
| LRU Cache | Medium | Hash + doubly linked list | #146 |
| Copy List with Random Pointer | Medium | Hash mapping | #138 |
| Flatten Multilevel Doubly Linked List | Medium | Recursive flattening | #430 |
| Insert into a Cyclic Sorted List | Medium | Pointer traversal | #708 |

---

### PHASE 3: STACKS & QUEUES

#### Pattern: Monotonic Stack
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Next Greater Element I | Easy | Monotonic stack | #496 |
| Daily Temperatures | Medium | Monotonic stack | #739 |
| Largest Rectangle in Histogram | Hard | Monotonic stack | #84 |
| Trapping Rain Water | Hard | Monotonic stack/two pointer | #42 |
| Maximal Rectangle | Hard | Histogram extension | #85 |

#### Pattern: Stack Applications
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Valid Parentheses | Easy | Stack | #20 |
| Min Stack | Easy | Stack with extra info | #155 |
| Evaluate Reverse Polish Notation | Medium | Stack | #150 |
| Simplify Path | Medium | Stack | #71 |
| Basic Calculator | Hard | Stack/state machine | #224 |

#### Pattern: Queue Applications
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Moving Average from Data Stream | Easy | Queue | #346 |
| Number of Recent Calls | Easy | Deque | #933 |
| Sliding Window Maximum | Hard | Monotonic deque | #239 |
| Desiccated Island | Hard | Multi-source BFS | #1162 |
| Walls and Gates | Medium | Multi-source BFS | #286 |

#### Pattern: Deque
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Sliding Window Maximum | Hard | Monotonic deque | #239 |
| Longest Continuous Subarray Abs Diff | Medium | Deque | #1438 |
| Maximum in Sliding Window | Hard | Deque | #239 |
| Reveal Cards In Increasing Order | Medium | Deque simulation | #950 |
| Zig-Zag Iterator | Medium | Deque | #281 |

---

### PHASE 4: HASHING

#### Pattern: HashMap/Set
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Contains Duplicate | Easy | HashSet | #217 |
| Valid Anagram | Easy | Character count | #242 |
| Group Anagrams | Medium | Hash + sort | #49 |
| Isomorphic Strings | Easy | Character mapping | #205 |
| Happy Number | Easy | HashSet cycle detection | #202 |

#### Pattern: Two Sum Variants
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Two Sum | Easy | HashMap | #1 |
| Two Sum II | Easy | Two pointers sorted | #167 |
| Two Sum III | Easy | HashMap + design | #170 |
| Two Sum Closest | Medium | Sorted + two pointer | #16 |
| Two Sum Less Than K | Easy | Sorted + two pointer | #1099 |

#### Pattern: LRU Cache & Complex
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| LRU Cache | Medium | Hash + doubly linked list | #146 |
| LFU Cache | Hard | Hash + min-heap | #460 |
| All O(1) Data Structure | Hard | Hash + doubly linked list | #432 |
| Random Pick with Weight | Medium | Prefix sum + binary search | #528 |
| Insert Delete GetRandom O(1) | Hard | Hash + array | #380 |

#### Pattern: Character/Frequency
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| First Unique Character | Easy | HashMap | #387 |
| Majority Element | Easy | HashMap/Moore voting | #169 |
| Top K Frequent Elements | Medium | Heap/bucket sort | #347 |
| Frequent Word Phrase | Medium | HashMap | #1157 |
| Word Pattern | Easy | HashMap/bijection | #290 |

---

### PHASE 5: SORTING & BINARY SEARCH

#### Pattern: Binary Search
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Binary Search | Easy | Classic binary search | #704 |
| First Bad Version | Easy | Binary search boundary | #278 |
| Search Insert Position | Easy | Binary search position | #35 |
| Search in Rotated Sorted Array | Medium | Adjusted binary search | #33 |
| Find K Closest Elements | Medium | Binary search + two pointer | #658 |

#### Pattern: Search on Answer
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Minimum in Rotated Sorted Array | Medium | Binary search | #153 |
| Find Peak Element | Medium | Binary search | #162 |
| Capacity To Ship Packages | Medium | Binary search on answer | #1011 |
| Magnetic Force Between Balls | Medium | Binary search on answer | #1552 |
| Koko Eating Bananas | Medium | Binary search on answer | #875 |

#### Pattern: Sorting
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Sort Array | Easy | Merge/quick sort | #912 |
| Merge Sorted Array | Easy | Two pointer merge | #88 |
| Largest Number | Medium | Custom comparator | #179 |
| Smallest Range Covering Elements | Hard | Heap/sorting | #632 |
| Pancake Sorting | Medium | Simulation | #969 |

#### Pattern: Kth Element
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Kth Largest Element | Easy | Min-heap/quick select | #215 |
| Kth Smallest Element in BST | Easy | In-order traversal | #230 |
| Find the Kth Smallest Sum | Hard | Min-heap + DP | #671 |
| Kth Smallest in Multiplication Table | Hard | Binary search | #668 |
| K Closest Points to Origin | Medium | Max-heap | #973 |

---

### PHASE 6-7: TREES & GRAPHS

#### Pattern: Binary Tree Traversal
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Binary Tree Inorder Traversal | Easy | DFS recursion | #94 |
| Binary Tree Level Order | Easy | BFS queue | #102 |
| Binary Tree Zigzag | Medium | BFS with direction | #103 |
| Boundary of Binary Tree | Medium | DFS + cases | #545 |
| Vertical Order Traversal | Medium | DFS + column mapping | #987 |

#### Pattern: BST Operations
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Validate Binary Search Tree | Easy | DFS with bounds | #98 |
| Insert into BST | Easy | Recursion | #701 |
| Delete Node in BST | Medium | Cases handling | #450 |
| Kth Smallest in BST | Easy | In-order traversal | #230 |
| Lowest Common Ancestor of BST | Easy | BST property | #235 |

#### Pattern: Tree DP
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Maximum Path Sum | Hard | Tree DP | #124 |
| Binary Tree Maximum Path Sum | Hard | Post-order DFS | #124 |
| Diameter of Binary Tree | Easy | DFS + height | #543 |
| House Robber III | Medium | Tree DP | #337 |
| Maximum Binary Tree | Medium | Recursion | #654 |

#### Pattern: Segment Tree / Advanced Trees
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Range Sum Query 2D | Medium | Prefix sum 2D | #304 |
| Range Sum Query Mutable | Medium | Segment tree | #307 |
| Count of Range Sum | Hard | Merge sort inversion | #327 |
| Reverse Pairs | Hard | Merge sort | #493 |
| Trie (Prefix Tree) | Medium | Trie construction | #208 |

#### Pattern: Graph Traversal (DFS/BFS)
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Number of Islands | Medium | DFS/BFS | #200 |
| Surrounded Regions | Medium | DFS boundary | #130 |
| Walls and Gates | Medium | Multi-source BFS | #286 |
| Rotting Oranges | Medium | Multi-source BFS | #994 |
| Pacific Atlantic Water Flow | Medium | DFS from edges | #417 |

#### Pattern: Shortest Path
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Shortest Path in Grid I | Easy | BFS | #1091 |
| Network Delay Time | Medium | Dijkstra | #743 |
| Path with Minimum Effort | Medium | Dijkstra/Prim | #1631 |
| Dijkstra's Algorithm | Medium | Dijkstra | Custom |
| Swim in Rising Water | Hard | Union-find/Dijkstra | #778 |

#### Pattern: MST (Minimum Spanning Tree)
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Minimum Spanning Tree | Medium | Kruskal/Prim | Custom |
| Connecting Cities With Minimum Cost | Medium | Kruskal | #1135 |
| Min Cost to Connect All Points | Medium | Prim's algorithm | #1584 |
| Cheapest Flights Within K Stops | Medium | Bellman-Ford | #787 |

#### Pattern: Topological Sort
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Course Schedule | Medium | Topological sort | #207 |
| Course Schedule II | Medium | Topological sort | #210 |
| Alien Dictionary | Hard | Topological sort | #269 |
| Build Order | Medium | Topological sort | Custom |
| Sequence Reconstruction | Medium | Topological sort | #444 |

#### Pattern: Union-Find
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Union-Find | Easy | DSU template | Custom |
| Friend Circles | Medium | Union-find | #547 |
| Number of Islands II | Hard | Union-find dynamic | #305 |
| Redundant Connection | Medium | Union-find cycle | #684 |
| Most Stones Removed | Medium | Union-find | #947 |

---

### PHASE 8: RECURSION & BACKTRACKING

#### Pattern: Permutations & Combinations
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Permutations | Medium | Backtracking swap | #46 |
| Permutations II | Medium | Backtracking dedup | #47 |
| Combinations | Medium | Backtracking select | #77 |
| Combination Sum | Medium | Backtracking reuse | #39 |
| Combination Sum II | Medium | Backtracking no reuse | #40 |

#### Pattern: Subsets
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Subsets | Easy | Bit/recursion | #78 |
| Subsets II | Medium | Backtracking dedup | #90 |
| Power Set | Easy | Bit manipulation | Custom |
| All Subsets of Size K | Medium | Backtracking | Custom |

#### Pattern: String Generation
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Letter Combinations of Phone Number | Medium | Backtracking | #17 |
| Generate Parentheses | Medium | Backtracking validity | #22 |
| IP Addresses | Medium | Backtracking segments | #93 |
| Restore IP Addresses | Medium | Backtracking | #93 |
| Word Search | Medium | Backtracking grid | #79 |

#### Pattern: Partition & Palindrome
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Palindrome Partitioning | Medium | Backtracking | #131 |
| Palindrome Partitioning II | Hard | DP + backtracking | #132 |
| Partition Equal Subset Sum | Medium | DP/backtracking | #416 |
| Partition to K Equal Sum Subsets | Medium | Backtracking pruning | #698 |

#### Pattern: N-Queens & Constraints
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| N-Queens | Hard | Backtracking constraints | #51 |
| N-Queens II | Hard | Backtracking count | #52 |
| Sudoku Solver | Hard | Backtracking constraint | #37 |
| Wildcard Matching | Hard | DP/greedy | #44 |

---

### PHASE 9: DYNAMIC PROGRAMMING

#### Pattern: 1D DP
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Climbing Stairs | Easy | 1D DP | #70 |
| House Robber | Easy | 1D DP | #198 |
| Best Time to Buy Stock | Easy | One pass | #121 |
| Best Time to Buy Stock with Cooldown | Medium | State DP | #309 |
| Maximum Sum of Non-Adjacent Elements | Medium | 1D DP | #198 |

#### Pattern: 2D DP (Grid Paths)
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Unique Paths | Medium | 2D DP | #62 |
| Unique Paths II (Obstacles) | Medium | 2D DP | #63 |
| Minimum Path Sum | Medium | 2D DP | #64 |
| Dungeon Game | Hard | Reverse 2D DP | #174 |
| Distinct Subsequences | Hard | 2D DP | #115 |

#### Pattern: String DP (LCS, Edit Distance)
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Longest Common Subsequence | Medium | 2D DP | #1143 |
| Edit Distance | Medium | 2D DP | #72 |
| Interleaving String | Medium | 2D DP | #97 |
| Distinct Subsequences | Hard | 2D DP | #115 |
| Wildcard Matching | Hard | 2D DP greedy | #44 |

#### Pattern: Knapsack Variants
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| 0/1 Knapsack | Medium | Knapsack DP | Custom |
| Coin Change | Medium | Knapsack variant | #322 |
| Coin Change 2 | Medium | Knapsack count | #518 |
| Target Sum | Medium | 0/1 knapsack | #494 |
| Partition Equal Subset Sum | Medium | 0/1 knapsack | #416 |

#### Pattern: Tree DP
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| House Robber III | Medium | Tree DP | #337 |
| Maximum Path Sum | Hard | Tree DP | #124 |
| Binary Tree Maximum Path Sum | Hard | Post-order | #124 |
| Diameter of Binary Tree | Easy | DFS height | #543 |
| Longest Path in Tree | Hard | Tree DP | Custom |

#### Pattern: Digit DP
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Count Integer with K Digits | Hard | Digit DP | Custom |
| Numbers At Most N Given Digit Set | Hard | Digit DP | #902 |
| Count Smaller Numbers After Self | Hard | Merge sort / BIT | #315 |
| Digit DP Template | Hard | Digit DP | Custom |

#### Pattern: Bitmask DP
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Assign Cookies to Children | Hard | Bitmask DP | Custom |
| Traveling Salesman Problem | Hard | Bitmask DP | #943 |
| Shortest Path Visiting All Nodes | Hard | Bitmask DP | #847 |
| Maximum XOR of Two Numbers in Array | Medium | Trie/brute | #421 |

---

### PHASE 10: GREEDY ALGORITHMS

#### Pattern: Activity Selection & Scheduling
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Meeting Rooms | Easy | Greedy sorting | #252 |
| Meeting Rooms II | Medium | Greedy interval | #253 |
| Video Stitching | Medium | Greedy jump | #1024 |
| Interval Scheduling Maximization | Medium | Greedy | Custom |
| Jump Game | Medium | Greedy reach | #55 |

#### Pattern: Interval Optimization
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Merge Intervals | Medium | Sorting | #56 |
| Insert Interval | Medium | Greedy merge | #57 |
| Non-overlapping Intervals | Medium | Greedy | #435 |
| Interval Scheduling | Medium | Greedy sort end | Custom |

#### Pattern: Greedy Choice
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Gas Station | Medium | Greedy observation | #134 |
| Jump Game | Medium | Greedy reach | #55 |
| Jump Game II | Medium | Greedy min jumps | #45 |
| Candy | Hard | Two pass greedy | #135 |
| Largest Number | Medium | Custom comparator | #179 |

#### Pattern: Huffman & Encoding
| Problem | Difficulty | Pattern | Link |
|---------|-----------|---------|------|
| Huffman Coding | Medium | Priority queue | Custom |
| Reorganize String | Medium | Greedy sorting | #767 |
| Queue Reconstruction | Medium | Greedy sorting | #406 |
| Assign Cookies | Easy | Two pointers | #455 |

---

## 8. Complete Learning Roadmap

### Level 0: Prerequisites (0.5 weeks)
**Before starting DSA, ensure you know:**

- [ ] Basic Programming (loops, conditions, functions)
- [ ] Arrays and basic operations
- [ ] String basics
- [ ] Time complexity notation (Big O, Omega, Theta)
- [ ] Space complexity basics

**Resources:**
- GeeksforGeeks Time Complexity
- Khan Academy Asymptotic Notation

---

### Level 1: Foundations (Weeks 1-3)

**Topics:**
- Arrays & Strings fundamentals
- Basic Sorting (Bubble, Insertion, Selection)
- Basic Searching (Linear, Binary)
- Complexity Analysis (Big O)

**Daily Time:** 1.5-2 hours
**Week Breakdown:**
- Day 1-2: Array fundamentals + operations
- Day 3-4: String manipulation
- Day 5-6: Big O Analysis
- Day 7: Review + 3 LeetCode problems

**Practice:** 15-20 easy problems
**Milestone Checkpoint:** Can solve 2-3 array/string easy problems without hints

---

### Level 2: Core Data Structures (Weeks 4-6)

**Topics:**
- Linked Lists (all operations)
- Stacks & Queues
- Hashing (HashMap, HashSet)
- Advanced Sorting (Merge, Quick, Heap)

**Daily Time:** 2-2.5 hours
**Week Breakdown:**

**Week 4: Linked Lists**
- Day 1-2: Linked list structure + basic operations
- Day 3-4: Reversal + two pointers
- Day 5-6: Advanced patterns
- Day 7: Review + problems

**Week 5: Stacks & Queues**
- Day 1-2: Stack applications
- Day 3-4: Queue + Deque + Monotonic patterns
- Day 5-7: Problems + review

**Week 6: Hashing**
- Day 1-2: HashMap/HashSet fundamentals
- Day 3-4: Two sum variants
- Day 5-6: Advanced hashing (LRU)
- Day 7: Review + problems

**Practice:** 20-25 medium problems
**Milestone Checkpoint:** Can design simple data structures, solve medium linked list/stack/hash problems

---

### Level 3: Searching & Optimization (Weeks 7-8)

**Topics:**
- Binary Search variants
- Search on Answer
- Sliding Window
- Prefix Sum
- Two Pointers

**Daily Time:** 2-2.5 hours

**Week 7: Binary Search & Optimization**
- Day 1-2: Binary search variants
- Day 3-4: Search on answer pattern
- Day 5-7: Problems + review

**Week 8: Sliding Window & Two Pointers**
- Day 1-2: Sliding window fixed/variable
- Day 3-4: Two pointer patterns
- Day 5-6: Prefix sum applications
- Day 7: Review + problems

**Practice:** 20-25 medium-hard problems
**Milestone Checkpoint:** Can handle complex array problems, sliding window, binary search variants

---

### Level 4: Trees & Graph Fundamentals (Weeks 9-11)

**Topics:**
- Binary Trees (all traversals)
- Binary Search Trees
- Heaps & Priority Queues
- Graphs (representation, DFS, BFS)
- Shortest Path (Dijkstra)
- Topological Sort

**Daily Time:** 2.5-3 hours

**Week 9: Trees & Heaps**
- Day 1-2: Tree traversals
- Day 3-4: BST operations + validation
- Day 5-6: Heaps + priority queues
- Day 7: Review + problems

**Week 10: Graph Basics**
- Day 1-2: Graph representation
- Day 3-4: DFS + BFS patterns
- Day 5-6: Shortest path algorithms
- Day 7: Review + problems

**Week 11: Advanced Graphs**
- Day 1-2: Topological sort
- Day 3-4: MST (Kruskal/Prim)
- Day 5-6: Union-Find applications
- Day 7: Review + problems

**Practice:** 25-30 medium-hard problems
**Milestone Checkpoint:** Can solve graph/tree medium problems, understand traversal patterns

---

### Level 5: Advanced Algorithms (Weeks 12-14)

**Topics:**
- Recursion & Backtracking
- Dynamic Programming (1D, 2D, variants)
- Greedy Algorithms
- Advanced Patterns

**Daily Time:** 2.5-3 hours

**Week 12: Recursion & Backtracking**
- Day 1-2: Recursion fundamentals
- Day 3-4: Permutations + combinations
- Day 5-6: Constraint satisfaction (N-Queens, Sudoku)
- Day 7: Review + problems

**Week 13: Dynamic Programming Basics**
- Day 1-2: 1D DP (climbing stairs, house robber)
- Day 3-4: 2D DP (unique paths, knapsack)
- Day 5-6: String DP (LCS, edit distance)
- Day 7: Review + problems

**Week 14: Advanced DP & Greedy**
- Day 1-2: Tree DP
- Day 3-4: Game theory DP
- Day 5-6: Greedy algorithms
- Day 7: Review + problems

**Practice:** 30-40 medium-hard problems
**Milestone Checkpoint:** Can identify DP problems, solve most medium DP problems, understand greedy

---

### Level 6: Specialized Topics (Weeks 15-16)

**Topics:**
- Segment Trees & Fenwick Trees
- Trie data structure
- Advanced String Algorithms (KMP, Z-Algorithm)
- Number Theory & Bit Manipulation
- Geometry problems

**Daily Time:** 2.5-3 hours

**Week 15: Advanced Data Structures**
- Day 1-2: Trie construction + applications
- Day 3-4: Segment tree + queries
- Day 5-6: Fenwick tree (Binary Indexed Tree)
- Day 7: Review + problems

**Week 16: Specialized Algorithms**
- Day 1-2: Bit manipulation techniques
- Day 3-4: Number theory algorithms
- Day 5-6: String algorithms (KMP, Z-Algorithm)
- Day 7: Review + problems

**Practice:** 20-25 hard problems
**Milestone Checkpoint:** Can tackle most hard problems, understand advanced data structures

---

## 9. Pattern-Based Study Plan (12 Weeks)

### Weekly Breakdown

```
WEEK 1: ARRAYS & STRINGS
- Monday: Understand prefix sum, two pointers concepts
- Tuesday: Implement prefix sum + solve 2 problems
- Wednesday: Implement two pointers + solve 2 problems
- Thursday: Sliding window basics + solve 2 problems
- Friday: Greedy array patterns + solve 1 problem
- Saturday: Review + practice 3 harder problems
- Sunday: Reflection + consolidation

Problems to Solve This Week:
Easy: Range Sum, Two Sum, Valid Palindrome, Longest Substring
Medium: Subarray Sum, 3Sum, Container, Trapping Water
Hard: Best Time to Buy Stock IV, Burst Balloons

WEEK 2: LINKED LISTS & STACKS
- Monday: Linked list basics + Slow-Fast pointer pattern
- Tuesday: Implement linked list reversal + solve 2 problems
- Wednesday: Stack pattern + monotonic stack
- Thursday: Queue + Deque patterns
- Friday: LRU Cache design
- Saturday: Review + solve harder problems
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Reverse List, Valid Parentheses, Min Stack
Medium: Cycle Detection, Remove Nth, Daily Temperatures
Hard: LRU Cache, Largest Rectangle, Merge K Lists

WEEK 3: HASHING & SEARCHING
- Monday: HashMap/HashSet foundations
- Tuesday: Two sum variants + solve 3 problems
- Wednesday: Binary search basics + 3 variants
- Thursday: Search on answer pattern
- Friday: Anagram + frequency patterns
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Contains Duplicate, Valid Anagram, First Unique
Medium: Group Anagrams, Search Rotated Array, Find Peak
Hard: All O(1) Data Structure, Smallest Range

WEEK 4: TREES & HEAP
- Monday: Tree traversals (inorder, preorder, postorder)
- Tuesday: BST operations + validation
- Wednesday: Heap + priority queue basics
- Thursday: Tree DP introduction
- Friday: LCA (Lowest Common Ancestor) problems
- Saturday: Review + advanced tree problems
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Tree Inorder, Validate BST, Diameter
Medium: Kth Smallest, Path Sum, Serialize Deserialize
Hard: Recover BST, Binary Tree Maximum Path Sum

WEEK 5: GRAPHS - FUNDAMENTALS
- Monday: Graph representation + DFS
- Tuesday: BFS + shortest path in unweighted
- Wednesday: Dijkstra's algorithm
- Thursday: Bellman-Ford + Floyd-Warshall
- Friday: Union-Find data structure
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Number of Islands (basic), Reachable Nodes
Medium: Number of Islands, Course Schedule, Union-Find
Hard: Path with Minimum Effort, Network Delay Time

WEEK 6: GRAPHS - ADVANCED
- Monday: Topological Sort patterns
- Tuesday: Minimum Spanning Tree (Kruskal/Prim)
- Wednesday: Strongly Connected Components
- Thursday: Bipartite + Matching
- Friday: Advanced graph patterns
- Saturday: Review + hard problems
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Reachable Nodes
Medium: Course Schedule II, Smallest Subtree, MST
Hard: Alien Dictionary, Network Delay Time, Redundant Connection

WEEK 7: RECURSION & BACKTRACKING
- Monday: Recursion fundamentals
- Tuesday: Permutations + combinations pattern
- Wednesday: Subsets + power set
- Thursday: String generation patterns
- Friday: Constraint satisfaction (N-Queens, Sudoku)
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Subsets, Permutations II (easy version)
Medium: Permutations, Combinations, Letter Combinations
Hard: N-Queens, Sudoku Solver, Word Search II

WEEK 8: DYNAMIC PROGRAMMING - 1D & 2D
- Monday: 1D DP fundamentals
- Tuesday: Climbing stairs + House robber variants
- Wednesday: 2D DP - grid paths
- Thursday: Unique paths + obstacle variants
- Friday: Best time to buy stock variants
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Climbing Stairs, House Robber
Medium: Unique Paths, Min Path Sum, Best Time Stock III
Hard: Dungeon Game, Cherry Pickup

WEEK 9: DYNAMIC PROGRAMMING - STRING & ADVANCED
- Monday: String DP (LCS, Edit Distance)
- Tuesday: Longest Common Subsequence variants
- Wednesday: Edit Distance variants
- Thursday: Interleaving strings + regex matching
- Friday: Wildcard matching patterns
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Longest Palindromic Substring (basic)
Medium: Edit Distance, Longest Palindromic, Word Break
Hard: Distinct Subsequences, Regex Match, Wildcard Match

WEEK 10: DYNAMIC PROGRAMMING - KNAPSACK & VARIANTS
- Monday: 0/1 Knapsack fundamentals
- Tuesday: Coin change + coin change 2
- Wednesday: Target sum (knapsack variant)
- Thursday: Partition equal subset sum
- Friday: Knapsack space optimization
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Coin Change (1 coin, basic count)
Medium: Coin Change, Coin Change 2, Target Sum
Hard: Partition Equal Subset, 4Sum with Duplicates

WEEK 11: ADVANCED TOPICS - TRIE, SEGMENT TREE, ADVANCED DP
- Monday: Trie construction + word search
- Tuesday: Trie + pattern matching
- Wednesday: Segment tree + range queries
- Thursday: Fenwick tree (BIT) applications
- Friday: Bitmask DP introduction
- Saturday: Review + practice
- Sunday: Consolidation

Problems to Solve This Week:
Easy: Trie (basic), Search Suggestions
Medium: Word Search II, Range Sum Query, Inversion Count
Hard: Smallest Range, Trapping Rain Water II

WEEK 12: GREEDY, INTERVIEW PREP & FINAL REVIEW
- Monday: Greedy algorithm patterns
- Tuesday: Activity selection + interval problems
- Wednesday: Greedy choice problems (gas station, jump game)
- Thursday: Mock interview practice (easy-medium)
- Friday: Mock interview practice (medium-hard)
- Saturday: Review weak areas + final problems
- Sunday: Reflection + consolidation

Problems to Solve This Week:
Mixed: 5-10 random hard problems from all categories
Mock Interviews: 2-3 full mock interview sessions (45 min each)
```

---

## 10. Daily Practice Schedule

### Beginner Schedule (Days 1-42 / Weeks 1-6)

```
DAILY ROUTINE (1.5-2 hours)

Morning (30-45 min):
□ Read pattern/concept (5-10 min)
□ Implement algorithm template (10-15 min)
□ Trace through example (5-10 min)

Afternoon (45-60 min):
□ Solve 1 easy problem + review solution (20-25 min)
□ Solve 1 medium problem (25-35 min)
□ Debug + optimize if needed (10-15 min)

Evening (15-30 min):
□ Write code notes/summary
□ Identify weak areas
□ Plan tomorrow's study

WEEKLY (3-4 additional hours):
□ Saturday: Solve 3 harder problems
□ Sunday: Review + consolidate learning

DAILY PROBLEM COUNT:
- Beginner week: 3-4 problems/day (1-2 medium, 2-3 easy)
- Intermediate week: 4-5 problems/day (2-3 medium, 1-2 hard)
- Advanced week: 3-4 problems/day (1-2 hard, 1-2 medium)
```

### Intermediate Schedule (Days 43-84 / Weeks 7-12)

```
DAILY ROUTINE (2-2.5 hours)

Morning (45-60 min):
□ Review yesterday's weak problem (10-15 min)
□ Study new pattern/advanced concept (15-20 min)
□ Implement 2-3 variations (20-25 min)

Midday (60-90 min):
□ Solve 1 medium problem (20-30 min)
□ Solve 1 medium-hard problem (30-45 min)
□ Optimize + review (10-15 min)

Evening (30-45 min):
□ Solve 1 hard problem (or review if tired) (20-30 min)
□ Document patterns observed
□ Plan tomorrow

WEEKLY (4-5 additional hours):
□ Saturday: 2-3 hard problems + mock interview (practice with timer)
□ Sunday: Review weak topics + consolidate

DAILY PROBLEM COUNT:
- Early phase: 4-5 problems/day (2-3 medium, 1-2 hard)
- Late phase: 3-4 problems/day (1-2 hard, 1-2 medium)
```

### Advanced Schedule (Weeks 13-16+, Interview Prep)

```
DAILY ROUTINE (2.5-3 hours)

Morning (60 min):
□ Review one past hard problem (10-15 min)
□ Study advanced pattern (20-30 min)
□ Implement complex template (10-15 min)

Afternoon (90-120 min):
□ Solve 2 hard problems (45-60 min each)
□ Optimize + analyze patterns (20-30 min)

Evening (30-60 min):
□ MOCK INTERVIEW or
□ Document lessons learned
□ Identify patterns across problems

WEEKLY (5-6 additional hours):
□ Saturday: Full mock interview (90 min, 2 problems with explanation)
□ Sunday: Review + learn from mistakes

DAILY PROBLEM COUNT:
- Advanced: 2-3 hard problems/day
- Total solutions reviewed: 3-4/day
```

### Sustainability Tips

```
✓ Rotate problem sources (LeetCode, USACO, Codeforces)
✓ Take breaks (5-10 min every 45 min)
✓ Sleep 7-8 hours (critical for memory consolidation)
✓ Vary problem difficulty to avoid burnout
✓ Join study groups (accountability partners)
✓ Teach others what you learned (best way to consolidate)
✓ Review mistakes within 24 hours
✓ Spend 30% time on hard problems, 50% on medium, 20% on easy
✓ Skip a day if sick/burnt out (better to rest than force it)
```

---

## 11. Advanced Topics Deep Dive

### Topic 1: Segment Tree

**When to Use:**
- Range sum/min/max queries with point updates
- Interval problems needing fast queries

**Key Concepts:**
```
Tree structure: Parent = f(left, right)
Time: O(log n) per operation
Space: O(n)
```

**Template:**
```cpp
class SegmentTree {
    vector<int> tree;
    int n;
    
    void build(vector<int>& arr, int node, int start, int end) {
        if (start == end) {
            tree[node] = arr[start];
        } else {
            int mid = (start + end) / 2;
            build(arr, 2*node, start, mid);
            build(arr, 2*node+1, mid+1, end);
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }
    
    void update(int node, int start, int end, int idx, int val) {
        if (start == end) {
            tree[node] = val;
        } else {
            int mid = (start + end) / 2;
            if (idx <= mid) {
                update(2*node, start, mid, idx, val);
            } else {
                update(2*node+1, mid+1, end, idx, val);
            }
            tree[node] = tree[2*node] + tree[2*node+1];
        }
    }
    
    int query(int node, int start, int end, int l, int r) {
        if (r < start || end < l) return 0;
        if (l <= start && end <= r) return tree[node];
        int mid = (start + end) / 2;
        return query(2*node, start, mid, l, r) +
               query(2*node+1, mid+1, end, l, r);
    }
};
```

**Related Problems:**
- Range Sum Query Mutable (#307)
- Segment Tree Build (#439)
- Segment Tree Modify (#207)

---

### Topic 2: Fenwick Tree (Binary Indexed Tree)

**When to Use:**
- Cumulative frequency queries
- Counting inversions
- Range prefix operations

**Key Concepts:**
```
Tree indexed by powers of 2
Time: O(log n) per operation
Space: O(n)
Simpler than segment tree for sum queries
```

**Template:**
```cpp
class FenwickTree {
    vector<int> tree;
    int n;
    
public:
    FenwickTree(int n) {
        this->n = n;
        tree.assign(n + 1, 0);
    }
    
    void update(int idx, int delta) {
        while (idx <= n) {
            tree[idx] += delta;
            idx += idx & (-idx);  // Add last set bit
        }
    }
    
    int query(int idx) {
        int sum = 0;
        while (idx > 0) {
            sum += tree[idx];
            idx -= idx & (-idx);  // Remove last set bit
        }
        return sum;
    }
    
    int rangeQuery(int l, int r) {
        return query(r) - query(l - 1);
    }
};
```

**Related Problems:**
- Count Inversions (Merge sort alternative)
- Smallest Range (#632)
- Reverse Pairs (#493)

---

### Topic 3: Trie (Prefix Tree)

**When to Use:**
- Autocomplete/prefix matching
- Word search in dictionary
- IP routing

**Key Concepts:**
```
Node for each character
Each path represents a string
O(m) per operation (m = word length)
Space: O(n * 26) for English letters
```

**Template:**
```cpp
struct TrieNode {
    TrieNode* children[26];
    bool isEnd;
    TrieNode() {
        for (int i = 0; i < 26; i++) {
            children[i] = nullptr;
        }
        isEnd = false;
    }
};

class Trie {
public:
    TrieNode* root;
    
    Trie() {
        root = new TrieNode();
    }
    
    void insert(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) {
                node->children[idx] = new TrieNode();
            }
            node = node->children[idx];
        }
        node->isEnd = true;
    }
    
    bool search(string word) {
        TrieNode* node = root;
        for (char c : word) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return node->isEnd;
    }
    
    bool startsWith(string prefix) {
        TrieNode* node = root;
        for (char c : prefix) {
            int idx = c - 'a';
            if (!node->children[idx]) return false;
            node = node->children[idx];
        }
        return true;
    }
};
```

**Related Problems:**
- Implement Trie (#208)
- Word Search II (#212)
- Search Suggestions System (#1268)

---

### Topic 4: Bitmask DP

**When to Use:**
- Subset selection problems
- Traveling Salesman Problem (TSP)
- Small state spaces (n ≤ 20)

**Key Concepts:**
```
State = bitmask (which elements selected)
dp[mask][i] = optimal solution for mask ending at i
Time: O(2^n * n)
Space: O(2^n)
```

**Template:**
```cpp
// Example: TSP with bitmask DP
int tsp(vector<vector<int>>& dist, int n) {
    vector<vector<int>> dp(1 << n, vector<int>(n, INT_MAX));
    
    // Start from city 0
    dp[1][0] = 0;
    
    for (int mask = 1; mask < (1 << n); mask++) {
        for (int u = 0; u < n; u++) {
            if (!(mask & (1 << u))) continue;  // u not in mask
            if (dp[mask][u] == INT_MAX) continue;
            
            for (int v = 0; v < n; v++) {
                if (mask & (1 << v)) continue;  // v already in mask
                
                int newMask = mask | (1 << v);
                dp[newMask][v] = min(dp[newMask][v], 
                                     dp[mask][u] + dist[u][v]);
            }
        }
    }
    
    int result = INT_MAX;
    for (int u = 1; u < n; u++) {
        result = min(result, dp[(1 << n) - 1][u] + dist[u][0]);
    }
    return result;
}
```

**Related Problems:**
- Traveling Salesman (#943)
- Shortest Path Visiting All Nodes (#847)
- Assign Cookies to Children

---

### Topic 5: Meet-in-the-Middle

**When to Use:**
- Problems with 2^n complexity that can be split into 2^(n/2)
- Four sum variants
- Subset sum with large n

**Key Concepts:**
```
Split problem into two halves
Generate all solutions for each half
Combine results efficiently
Time: O(2^(n/2) * log 2^(n/2)) instead of O(2^n)
```

**Example: 4Sum**
```cpp
int fourSum(vector<int>& arr, int target) {
    int n = arr.size();
    int mid = n / 2;
    
    // Generate all pair sums for first half
    map<int, int> firstHalf;
    for (int i = 0; i < mid; i++) {
        for (int j = i + 1; j < mid; j++) {
            firstHalf[arr[i] + arr[j]]++;
        }
    }
    
    // Check pairs from second half
    int count = 0;
    for (int i = mid; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            int needed = target - arr[i] - arr[j];
            if (firstHalf.count(needed)) {
                count += firstHalf[needed];
            }
        }
    }
    
    return count;
}
```

---

### Topic 6: Advanced Graph Algorithms

#### Strongly Connected Components (SCC)

**Use:** Find all cycles in directed graph

**Algorithm: Tarjan or Kosaraju**
```cpp
// Kosaraju's Algorithm
void dfs1(int u, vector<vector<int>>& graph, vector<bool>& visited, stack<int>& st) {
    visited[u] = true;
    for (int v : graph[u]) {
        if (!visited[v]) {
            dfs1(v, graph, visited, st);
        }
    }
    st.push(u);
}

void dfs2(int u, vector<vector<int>>& reverseGraph, vector<bool>& visited) {
    visited[u] = true;
    for (int v : reverseGraph[u]) {
        if (!visited[v]) {
            dfs2(v, reverseGraph, visited);
        }
    }
}

int countSCC(vector<vector<int>>& graph) {
    int n = graph.size();
    stack<int> st;
    vector<bool> visited(n, false);
    
    // First DFS to fill stack
    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            dfs1(i, graph, visited, st);
        }
    }
    
    // Create reversed graph
    vector<vector<int>> reverseGraph(n);
    for (int u = 0; u < n; u++) {
        for (int v : graph[u]) {
            reverseGraph[v].push_back(u);
        }
    }
    
    // Second DFS on reversed graph
    fill(visited.begin(), visited.end(), false);
    int sccCount = 0;
    
    while (!st.empty()) {
        int u = st.top();
        st.pop();
        
        if (!visited[u]) {
            dfs2(u, reverseGraph, visited);
            sccCount++;
        }
    }
    
    return sccCount;
}
```

---

### Topic 7: Digit DP

**When to Use:**
- Count numbers with property up to N
- Numbers divisible by certain digit pattern

**Template:**
```cpp
int digitDP(string num) {
    int n = num.length();
    // dp[pos][tight][started]
    vector<vector<vector<int>>> dp(n + 1, 
        vector<vector<int>>(2, vector<int>(2, -1)));
    
    function<int(int, int, int)> solve = [&](int pos, int tight, int started) {
        if (pos == n) {
            return started ? 1 : 0;
        }
        
        if (dp[pos][tight][started] != -1) {
            return dp[pos][tight][started];
        }
        
        int limit = tight ? (num[pos] - '0') : 9;
        int result = 0;
        
        for (int digit = 0; digit <= limit; digit++) {
            int newTight = tight && (digit == limit);
            int newStarted = started || (digit > 0);
            result += solve(pos + 1, newTight, newStarted);
        }
        
        return dp[pos][tight][started] = result;
    };
    
    return solve(0, 1, 0);
}
```

---

## 12. FAANG Interview Strategy

### Interview Pattern Recognition

#### Frequency of Topics (LeetCode Analysis)

| Topic | Frequency | Difficulty | Tips |
|-------|-----------|-----------|------|
| Arrays | 25% | Easy-Medium | Warm-up, always prepare |
| Strings | 15% | Easy-Medium | Don't underestimate |
| Trees | 20% | Medium-Hard | Practice all traversals |
| Graphs | 20% | Medium-Hard | Master DFS/BFS + shortest path |
| DP | 15% | Hard | Hardest, practice most |
| Others | 5% | Varies | Greedy, bit manipulation |

### Top 50 Most Frequently Asked Patterns

**Top 10:**
1. Two Sum / Hash problems
2. Reverse Linked List / Linked List operations
3. Longest Substring / Sliding Window
4. BFS / Shortest Path
5. DFS / Graph traversal
6. Climbing Stairs / 1D DP
7. Merge Sorted Array / Two Pointers
8. Permutations / Backtracking
9. Unique Paths / 2D DP
10. Valid Parentheses / Stack

**Important Variations:**
11. Binary Tree Level Order (BFS on tree)
12. Lowest Common Ancestor (Tree DP)
13. Course Schedule (Topological sort)
14. Minimum Window Substring (Sliding window)
15. Trapping Rain Water (DP/Stack/Two pointers)
16. Word Ladder (BFS + hash)
17. Serialize Deserialize (Tree traversal)
18. Median of Two Sorted Arrays (Binary search)
19. Edit Distance (2D DP)
20. LRU Cache (Design)

### Interview Time Management

```
TOTAL TIME: 45 minutes

Minutes 0-5: CLARIFICATION
- Read problem carefully
- Ask clarifying questions
- Discuss constraints
- Confirm input/output format

Minutes 5-10: EXAMPLES & APPROACH
- Write 2-3 examples
- Explain brute force
- Discuss optimization
- Get interviewer's feedback

Minutes 10-25: IMPLEMENTATION
- Code clean solution
- Handle edge cases
- Test on examples
- Explain while coding

Minutes 25-40: TESTING & OPTIMIZATION
- Test on provided examples
- Test edge cases
- Walk through code
- Discuss time/space complexity
- Can we optimize further?

Minutes 40-45: QUESTIONS & WRAP-UP
- Ask follow-up questions
- Discuss edge cases you missed
- Ask what you could improve
- Thank interviewer
```

### Interview Checklist

```
BEFORE INTERVIEW
□ 20-30 min warm-up (1-2 easy problems)
□ Calm mind, well-rested
□ Quiet environment
□ Water nearby

DURING INTERVIEW
□ Introduce yourself
□ Ask clarifying questions
□ Think out loud
□ Code incrementally (test at each step)
□ Don't optimize prematurely
□ Test thoroughly

COMMON MISTAKES TO AVOID
✗ Not asking clarifying questions
✗ Jumping to code without planning
✗ Not testing enough
✗ Off-by-one errors
✗ Not considering edge cases
✗ Poor variable naming
✗ No comments in code
✗ Not explaining thought process
✗ Silent debugging
✗ Giving up too quickly
```

### Top Interview Tricky Patterns

| Pattern | Red Flag | Solution |
|---------|----------|----------|
| "Find element" in rotated array | Special binary search | Identify which half is rotated |
| "Maximum subarray" | Greedy or DP | Think Kadane's algorithm |
| "Palindrome" + "substrings" | Expand around center | O(n²) solution exists |
| "Water trapping" | Complex DP/geometry | Stack or two pointers works |
| "Serialize tree" | Seems hard | Just do level-order or pre-order |
| "LCA" on tree | Might think LCA = binary search | Use recursion smartly |
| "Course prerequisites" | Graph problem in disguise | Topological sort |
| "Median in stream" | Seems impossible | Use two heaps |
| "Duplicate detection" + "follow-up" | Hash might not be best | Bit manipulation / in-place |
| "K-th element" efficiently | Quick select | O(n) average time |

### Common Interview Questions

**Clarification Questions to Ask:**
```
"Can the array be empty?"
"Can there be negative numbers?"
"Are there duplicates?"
"Is the array sorted?"
"What should we return if no solution?"
"What's the size of the input?"
"Do I need to preserve input?"
"Can I use extra space?"
"Do I need to optimize for time or space?"
```

**Answers to Common Follow-ups:**
```
"Can you do it in O(1) space?"
- Only if specifically asked; mention if possible

"Can you do it in better than O(n log n)?"
- Check if counting sort or radix sort applies

"How would you test this?"
- Mention edge cases: empty, single, large, duplicates

"What if the input is very large?"
- Discuss space-time tradeoffs

"How would you optimize for production?"
- Mention caching, preprocessing, indexing
```

### FAANG-Specific Patterns

#### Facebook/Meta
- **Common:** Graph (Social network), Dynamic Programming, Array manipulation
- **Focus:** BFS, DFS, DP on games, system design ideas
- **Hard Problems:** Graph connectivity, social features

#### Google
- **Common:** Complex DP, Graphs, Trees, System Design implications
- **Focus:** Optimization tricks, generalization, scalability
- **Hard Problems:** Digit DP, advanced DP variants

#### Amazon
- **Common:** Trees, Arrays, System Design heavy
- **Focus:** Implementation details, edge cases, scalability
- **Hard Problems:** Tree traversals, LRU Cache, design patterns

#### Apple
- **Common:** Arrays, Strings, Some system design
- **Focus:** Clean code, optimization, practical problems
- **Hard Problems:** Bit manipulation, practical patterns

#### Microsoft
- **Common:** Arrays, Trees, DP, some unique patterns
- **Focus:** Problem variations, thorough testing
- **Hard Problems:** DP variants, complex trees

### 30-Day Interview Prep Plan

```
DAYS 1-5: WARM-UP & FUNDAMENTALS
- Day 1-2: Arrays (5 easy problems)
- Day 3-4: Strings (5 easy problems)
- Day 5: Hashing (3 easy problems)

DAYS 6-10: LINEAR DATA STRUCTURES
- Day 6-7: Linked Lists (3 medium problems)
- Day 8: Stacks (2 medium problems)
- Day 9: Queues/Deque (2 medium problems)
- Day 10: Review + 2 harder variants

DAYS 11-15: SEARCHING & SORTING
- Day 11-12: Binary Search variants (4 medium problems)
- Day 13-14: Sliding Window (4 medium problems)
- Day 15: Two Pointers (2 medium problems)

DAYS 16-20: TREES & GRAPHS
- Day 16-17: Tree Basics (4 medium problems)
- Day 18: BST (2 medium problems)
- Day 19-20: Graph DFS/BFS (4 medium problems)

DAYS 21-25: DYNAMIC PROGRAMMING
- Day 21-22: 1D DP (3 medium problems)
- Day 23-24: 2D DP (3 medium problems)
- Day 25: String DP (1 hard problem)

DAYS 26-28: ADVANCED & PATTERNS
- Day 26: Backtracking (2 medium problems)
- Day 27: Advanced algorithms (2 hard problems)
- Day 28: Mixed hard problems (3)

DAYS 29-30: MOCK INTERVIEWS & FINAL REVIEW
- Day 29: Full mock interview #1 (90 min, 2 problems)
- Day 30: Full mock interview #2 (90 min, 2 problems)

TOTAL: 60+ problems solved
- Easy: 15-20 (warm-up)
- Medium: 30-35 (main practice)
- Hard: 10-15 (final preparation)
```

---

## Bonus: Problem-Solving Checklist

### Before Coding
```
□ Read problem 2-3 times
□ Identify input/output
□ Understand constraints
□ Ask clarifying questions
□ Write down examples
□ Explain approach to interviewer
□ Get feedback before coding
```

### While Coding
```
□ Write clean, readable code
□ Use meaningful variable names
□ Add comments for complex parts
□ Test on examples while coding
□ Handle null/edge cases
□ Increment/decrement carefully (off-by-one)
```

### After Coding
```
□ Test on all provided examples
□ Test on edge cases (empty, single, large)
□ Trace through code once
□ Check time complexity
□ Check space complexity
□ Discuss optimizations
□ Ask if can do better
```

---

## Final Summary Table

| Difficulty | Week | Topics | Focus | Problems |
|-----------|------|--------|-------|----------|
| Beginner | 1-3 | Arrays, Strings, Sorting | Fundamentals | 15-20 |
| Intermediate | 4-8 | LL, Stack, Queue, Trees, Graph | Core DS | 40-50 |
| Advanced | 9-12 | DP, Backtracking, Advanced | Algorithms | 40-50 |
| Expert | 13+ | Specialized, System Design | Interview Prep | 20-30 |

**Total for Complete Mastery: 120-150 problems**

**Time Investment:**
- Beginner → Intermediate: 3-4 weeks
- Intermediate → Advanced: 4-6 weeks
- Advanced → Expert: 4-8 weeks
- **Total: 12-16 weeks (3-4 months) for complete mastery**

---

## References & Resources

### Official Documentation
- LeetCode Problem List & Discuss
- GeeksforGeeks DSA Tutorial
- VisuAlgo Algorithm Visualizations
- Big-O Cheat Sheet

### Practice Platforms
- LeetCode (primary)
- CodeSignal (interview practice)
- HackerRank (competitive)
- Codeforces (advanced)

### Learning Resources
- AlgoExpert (video explanations)
- Striver's DSA Sheet (comprehensive)
- NeetCode (interview focus)
- Problem Setters: LeetCode, Codeforces, AtCoder

---

**Last Updated:** March 2026

This guide covers 100+ algorithms, 200+ problems, and is your complete DSA preparation blueprint. Study systematically, solve incrementally, and master every pattern!
