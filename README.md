# dsa_patterns_advanced

# Advanced DSA Pattern Identification Handbook
### Interview-focused | C++ friendly | Beginner → Advanced

> Built by expanding the uploaded **DSA Pattern Identification** guide. The original guide covers arrays, two pointers, sliding window, hashing, searching, stacks, linked lists, trees, backtracking, divide & conquer, graphs, heaps, tries, DP, greedy and sorting. This edition retains that identification-first approach and adds advanced subpatterns, decision rules, complexity, traps and cross-platform practice links.

---

## How to use this handbook

For every problem, do not guess an algorithm from one keyword. Use this sequence:

1. **Classify the input:** array, string, linked list, tree, graph, matrix, stream, intervals?
2. **Classify the required output:** existence, count, one answer, all answers, minimum/maximum, shortest path, range query?
3. **Check constraints:** `n`, value range, sortedness, negative numbers, updates, memory.
4. **Write brute force first:** identify the repeated work.
5. **Choose the pattern:** exploit order, contiguity, repeated states, monotonicity, connectivity, or limited choices.
6. **Prove correctness:** explain why no valid answer is missed and why the chosen answer is optimal.
7. **State complexity:** include preprocessing and auxiliary space.

### Constraint-to-complexity quick guide

| Approximate n | Usually feasible target |
|---:|---|
| `n ≤ 20` | `O(2^n)`, backtracking, bitmask DP (with pruning) |
| `n ≤ 100` | `O(n^3)` may fit |
| `n ≤ 1,000` | `O(n^2)` may fit |
| `n ≤ 100,000` | `O(n log n)` or `O(n)` |
| `n ≥ 1,000,000` | Usually `O(n)` or near-linear |

These are rough guides; actual time limits, constants and language matter.

---

# 1. Master pattern decision tree

```mermaid
flowchart TD
    A([Read problem + constraints]) --> B{What is the input?}
    B -->|Array / String| C{Contiguous segment?}
    C -->|Yes| D{Fixed length?}
    D -->|Yes| E[Fixed Sliding Window]
    D -->|No| F{Can valid window expand/shrink monotonically?}
    F -->|Yes| G[Variable Sliding Window]
    F -->|No| H[Prefix Sum / Prefix XOR / DP]
    C -->|No| I{Sorted or monotonic?}
    I -->|Pair / triplet / partition| J[Two Pointers]
    I -->|Search position / boundary| K[Binary Search]
    I -->|Top K / repeated best| L[Heap]
    I -->|Frequency / complement / grouping| M[Hash Map]
    B -->|Linked List| N[Fast-Slow / Reversal / Dummy Node]
    B -->|Tree| O{Level-wise or path/subtree?}
    O -->|Level / minimum depth| P[BFS]
    O -->|Path / height / subtree| Q[DFS / Tree DP]
    B -->|Graph / Grid| R{Goal?}
    R -->|Fewest edges| S[BFS]
    R -->|Weighted shortest path| T[Dijkstra / Bellman-Ford]
    R -->|Dependencies| U[Topological Sort]
    R -->|Dynamic connectivity| V[DSU]
    R -->|All paths / components| W[DFS]
    B -->|Choices / combinations| X{Need all answers or optimum?}
    X -->|All valid constructions| Y[Backtracking]
    X -->|Count / min / max with repeated state| Z[Dynamic Programming]
    X -->|Provably safe local choice| AA[Greedy]
    B -->|Range queries + updates| AB[Fenwick / Segment Tree]
```

## The most important distinction table

| Signal | First pattern to test | Important condition |
|---|---|---|
| Contiguous subarray + fixed `k` | Sliding window | Maintain exactly `k` elements |
| Contiguous subarray + sum `k` | Prefix sum + map | Handles negative values |
| Positive numbers + shortest/longest sum window | Variable window | Window validity must be monotonic |
| Sorted pair/triplet | Two pointers | Sorting may change original indices |
| First/last valid index | Binary search boundary | Predicate must be monotonic |
| Next greater/smaller | Monotonic stack | Maintain candidate indices |
| Maximum/minimum in every window | Monotonic deque | Remove expired indices |
| Kth / top K | Heap or Quickselect | Choose based on streaming vs one-time selection |
| All combinations | Backtracking | Prune invalid partial states |
| Best/count with repeated state | DP | Define state and transition |
| Minimum steps, unweighted graph | BFS | Each edge has equal cost |
| Weighted shortest path, nonnegative edges | Dijkstra | No negative edge weights |
| Repeated connectivity queries | DSU | Great for incremental union operations |
| Range query + point update | Fenwick / Segment Tree | Choose based on operation type |
| Prefix dictionary / autocomplete | Trie | Many shared prefixes |

---

# 2. Arrays and strings: core + advanced patterns

## 2.1 Two Pointers

**Recognize:** sorted array + pair/triplet target; compare both ends; remove duplicates in-place; merge two sorted sequences.

**Variants**
- Opposite-direction pointers: `left` and `right` move inward.
- Same-direction read/write pointers: compact or overwrite in-place.
- Fast/slow pointers: process elements while maintaining a gap or filtering.
- Three pointers: 3Sum, Dutch National Flag, partitioning.
- Multi-array pointers: merge/intersection of sorted arrays.

**Brute force signal:** checking every pair (`O(n²)`) where sorting/order can eliminate candidates.

```mermaid
flowchart LR
    A[Sorted array] --> B[left = 0, right = n-1]
    B --> C{sum compared to target}
    C -->|Too small| D[left++]
    C -->|Too large| E[right--]
    C -->|Equal| F[Record answer]
    D --> C
    E --> C
```

**Complexity:** usually `O(n)` after sorting; sorting adds `O(n log n)`.

**Trap:** two pointers are not automatically valid on unsorted data. Sorting may destroy index order; store original indices if required.

**Practice**
- LeetCode: [Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/), [3Sum](https://leetcode.com/problems/3sum/), [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
- GFG: [Two Pointers practice](https://www.geeksforgeeks.org/explore?page=1&category=two-pointers), [GFG 160](https://www.geeksforgeeks.org/explore?page=1&category=arrays)
- HackerRank: [Pairs](https://www.hackerrank.com/challenges/pairs/problem), [Sorting domain](https://www.hackerrank.com/domains/algorithms)

## 2.2 Sliding Window — fixed and variable

**Recognize:** contiguous subarray/substring with a window length or a condition such as at most `k`, at least `k`, distinct count, or maximum/minimum.

**Subpatterns**
1. Fixed-size window: sum/average/count of every window of size `k`.
2. Variable-size window: longest/shortest valid window.
3. At most `K` distinct: maintain frequencies and shrink while distinct count exceeds `K`.
4. Exactly `K`: `atMost(K) - atMost(K-1)` for count problems where the transformation applies.
5. Multiple constraints: maintain multiple frequencies/counters.
6. Monotonic deque window: max/min for every window.

```mermaid
flowchart TD
    A[Expand right pointer] --> B[Update window state]
    B --> C{Window invalid?}
    C -->|Yes| D[Move left + remove outgoing item]
    D --> C
    C -->|No| E[Update answer]
    E --> A
```

**Complexity:** typically `O(n)` because each pointer moves at most `n` times.

**Critical trap:** a normal variable sliding window for sum constraints generally relies on nonnegative values. With negative numbers, shrinking may not move the sum predictably; consider prefix sum + hashmap/deque instead.

**Practice**
- LeetCode: [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/), [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/), [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/), [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)
- GFG: [Sliding Window practice](https://www.geeksforgeeks.org/explore?page=1&category=sliding-window), [GFG 160](https://www.geeksforgeeks.org/explore)
- HackerRank: [Queries with Fixed Length](https://www.hackerrank.com/challenges/queries-with-fixed-length/problem), [Interview Preparation Kit](https://www.hackerrank.com/interview/interview-preparation-kit)

## 2.3 Prefix Sum, Prefix XOR and Difference Array

**Recognize:** many range-sum queries; count subarrays with exact sum; range updates; cumulative totals; XOR of a range.

- Prefix sum: `pref[i] = a[0] + ... + a[i]`.
- Range sum `[l,r]`: `pref[r] - pref[l-1]`.
- Prefix sum + hashmap: count previous prefixes equal to `current - k`.
- Prefix XOR: range XOR via XOR of two prefixes.
- Difference array: apply many range additions, then rebuild with a prefix pass.
- 2D prefix sum: rectangle sum queries in a matrix.

```mermaid
flowchart TD
    A[Array / many range queries] --> B{Operation}
    B -->|Static range sum| C[Prefix Sum]
    B -->|Count subarrays sum = k| D[Prefix Sum + HashMap]
    B -->|Many range additions| E[Difference Array]
    B -->|Range XOR| F[Prefix XOR]
    B -->|Rectangle sum| G[2D Prefix Sum]
```

**Complexity:** preprocessing `O(n)`, each static query `O(1)`; difference-array range update `O(1)` and final reconstruction `O(n)`.

**Practice**
- LeetCode: [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/), [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/), [Corporate Flight Bookings](https://leetcode.com/problems/corporate-flight-bookings/)
- GFG: [Prefix Sum practice](https://www.geeksforgeeks.org/explore?page=1&category=prefix-sum), [Array practice](https://www.geeksforgeeks.org/explore?page=1&category=arrays)
- HackerRank: [Array Manipulation](https://www.hackerrank.com/challenges/crush/problem), [Sparse Arrays](https://www.hackerrank.com/challenges/sparse-arrays/problem)

## 2.4 Kadane's Algorithm and Subarray Optimization

**Recognize:** maximum/minimum sum of a contiguous subarray, often with positive and negative values.

`current = max(x, current + x)`; `best = max(best, current)`.

**Advanced variants:** maximum circular subarray, maximum product subarray, 2D maximum submatrix (compression + Kadane), constrained maximum subarray (often prefix sums + deque).

**Trap:** all-negative arrays require initialization from the first element, not zero.

**Practice**
- LeetCode: [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/), [Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/), [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/)
- GFG: [Kadane's Algorithm](https://www.geeksforgeeks.org/problems/kadanes-algorithm-1587115620/1), [Array practice](https://www.geeksforgeeks.org/explore?page=1&category=arrays)
- HackerRank: [The Maximum Subarray](https://www.hackerrank.com/challenges/maxsubarray/problem), [Algorithms](https://www.hackerrank.com/domains/algorithms)

## 2.5 Hashing and Frequency Counting

**Recognize:** frequency, duplicates, anagrams, complement lookup, first/last occurrence, grouping, or replacing nested lookup loops.

**Subpatterns:** frequency map; value→index map; prefix→count map; set membership; canonical-key grouping; rolling hash.

**Trap:** distinguish counting distinct values from counting occurrences. For prefix-sum counting, initialize `freq[0] = 1`.

**Practice**
- LeetCode: [Two Sum](https://leetcode.com/problems/two-sum/), [Group Anagrams](https://leetcode.com/problems/group-anagrams/), [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
- GFG: [Hashing practice](https://www.geeksforgeeks.org/explore?page=1&category=hashing), [Two Sum](https://www.geeksforgeeks.org/problems/key-pair5616/1)
- HackerRank: [Sherlock and Anagrams](https://www.hackerrank.com/challenges/sherlock-and-anagrams/problem), [Frequency Queries](https://www.hackerrank.com/challenges/frequency-queries/problem)

## 2.6 Sorting + Sweep Line + Interval Merging

**Recognize:** overlapping intervals, events on a timeline, meeting rooms, maximum concurrent activity, or process items in sorted order.

**Subpatterns**
- Sort by start/end; merge overlapping intervals.
- Event sweep: convert start/end into events and process in coordinate order.
- Difference events: `+1` at start, `-1` after end (mind inclusive/exclusive boundaries).
- Two sorted lists: merge or intersect.
- Line sweep in geometry: process x-coordinates while maintaining active structures.

**Trap:** define whether intervals are closed `[l,r]` or half-open `[l,r)`. Tie ordering changes results.

**Practice**
- LeetCode: [Merge Intervals](https://leetcode.com/problems/merge-intervals/), [Insert Interval](https://leetcode.com/problems/insert-interval/), [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)
- GFG: [Merge Overlapping Intervals](https://www.geeksforgeeks.org/problems/overlapping-intervals--170633/1), [Sorting practice](https://www.geeksforgeeks.org/explore?page=1&category=sorting)
- HackerRank: [Minimum Loss](https://www.hackerrank.com/challenges/minimum-loss/problem), [Greedy domain](https://www.hackerrank.com/domains/algorithms)

## 2.7 Binary Search — index, boundary and answer space

**Recognize:** sorted search space, monotonic true/false condition, first/last occurrence, minimum feasible capacity, maximum feasible value.

**Subpatterns**
- Exact search.
- Lower bound / upper bound.
- First true / last true.
- Rotated sorted array.
- Binary search on answer: `feasible(mid)` is monotonic.
- Search in 2D sorted matrix.
- Binary search over time, capacity, distance, speed or answer value.

```mermaid
flowchart TD
    A[Define search interval] --> B[Calculate mid safely]
    B --> C[Evaluate predicate]
    C -->|Feasible / true| D[Keep possible answer side]
    C -->|Not feasible / false| E[Discard impossible side]
    D --> F{Interval remains?}
    E --> F
    F -->|Yes| B
    F -->|No| G[Return boundary / answer]
```

**Complexity:** `O(log n)` checks; answer-space search is `O(log R × cost(feasible))`.

**Trap:** binary search on answer requires monotonic feasibility. A numeric range alone is not enough.

**Practice**
- LeetCode: [Binary Search](https://leetcode.com/problems/binary-search/), [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/), [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/), [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)
- GFG: [Binary Search](https://www.geeksforgeeks.org/problems/binary-search-1587115620/1), [Allocate Minimum Pages](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1), [Searching practice](https://www.geeksforgeeks.org/explore?page=1&category=searching)
- HackerRank: [Minimum Time Required](https://www.hackerrank.com/challenges/minimum-time-required/problem), [Search domain](https://www.hackerrank.com/domains/algorithms)

## 2.8 Monotonic Stack

**Recognize:** next/previous greater or smaller element, nearest boundary, stock span, histogram rectangle, contribution of each element to subarray minima/maxima.

**Core idea:** keep indices in increasing or decreasing value order; pop elements that can no longer be answers.

**Advanced:** sum of subarray minimums, largest rectangle, maximal rectangle, remove K digits, Cartesian-tree intuition.

**Trap:** duplicate values require deliberate strict/non-strict comparisons to avoid double counting.

**Practice**
- LeetCode: [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/), [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/), [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/), [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/)
- GFG: [Next Greater Element](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1), [Stock Span Problem](https://www.geeksforgeeks.org/problems/stock-span-problem-1587115621/1), [Stack practice](https://www.geeksforgeeks.org/explore?page=1&category=stack)
- HackerRank: [Largest Rectangle](https://www.hackerrank.com/challenges/largest-rectangle/problem), [Data Structures](https://www.hackerrank.com/domains/data-structures)

## 2.9 Monotonic Queue / Deque

**Recognize:** maximum or minimum in every sliding window; shortest subarray under a prefix-sum condition; maintain best candidate in a moving range.

**Difference from stack:** a deque handles both monotonic value order and expiration by index.

**Practice**
- LeetCode: [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/), [Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)
- GFG: [Sliding Window Maximum](https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k/1), [Deque practice](https://www.geeksforgeeks.org/explore?page=1&category=deque)
- HackerRank: [Queries with Fixed Length](https://www.hackerrank.com/challenges/queries-with-fixed-length/problem), [Data Structures](https://www.hackerrank.com/domains/data-structures)

## 2.10 Heap / Priority Queue / Top K

**Recognize:** top K, Kth smallest/largest, repeatedly extract best candidate, merge K sorted streams, running median, scheduling by priority.

- Keep a min-heap of size K for K largest.
- Keep a max-heap of size K for K smallest.
- Two heaps: lower half max-heap + upper half min-heap for median.
- K-way merge: push the next candidate from each sorted source.

**Complexity:** often `O(n log k)` for top K, `O(n log k)` for K-way merge.

**Trap:** if you need the entire array sorted, sorting may be simpler. For one-time Kth selection, Quickselect can give average `O(n)`.

**Practice**
- LeetCode: [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/), [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/), [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/), [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)
- GFG: [Kth largest element](https://www.geeksforgeeks.org/problems/k-largest-elements4206/1), [Heap practice](https://www.geeksforgeeks.org/explore?page=1&category=heap)
- HackerRank: [Find the Running Median](https://www.hackerrank.com/challenges/find-the-running-median/problem), [Jesse and Cookies](https://www.hackerrank.com/challenges/jesse-and-cookies/problem)

## 2.11 Quickselect and Partitioning

**Recognize:** Kth smallest/largest or selection without needing a fully sorted array.

**Core:** partition around pivot; recurse/iterate only into the side containing target index.

**Complexity:** average `O(n)`, worst `O(n²)` with poor pivots; randomized pivots improve expected behavior.

**Practice**
- LeetCode: [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)
- GFG: [Kth Smallest](https://www.geeksforgeeks.org/problems/kth-smallest-element5635/1)
- HackerRank: [Intro to Tutorial Challenges](https://www.hackerrank.com/challenges/tutorial-intro/problem)

## 2.12 Bit Manipulation / Bitmasking

**Recognize:** powers of two, parity, XOR uniqueness, subsets for small `n`, compact state representation, set membership in a small universe.

**Useful operations**
- Check bit: `mask & (1 << i)`
- Set bit: `mask |= (1 << i)`
- Clear bit: `mask &= ~(1 << i)`
- Toggle bit: `mask ^= (1 << i)`
- Remove lowest set bit: `mask &= (mask - 1)`
- Is power of two: `n > 0 && (n & (n - 1)) == 0`

**Advanced:** subset enumeration, SOS DP, bitmask DP, XOR basis (advanced linear algebra over GF(2)).

**Trap:** use unsigned types carefully; shifting by the type width or shifting signed values can be undefined or unsafe.

**Practice**
- LeetCode: [Single Number](https://leetcode.com/problems/single-number/), [Counting Bits](https://leetcode.com/problems/counting-bits/), [Subsets](https://leetcode.com/problems/subsets/), [Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)
- GFG: [Bit Magic practice](https://www.geeksforgeeks.org/explore?page=1&category=bit-magic), [Find the odd occurring element](https://www.geeksforgeeks.org/problems/find-the-odd-occurence4820/1)
- HackerRank: [Lonely Integer](https://www.hackerrank.com/challenges/lonely-integer/problem), [Flipping bits](https://www.hackerrank.com/challenges/flipping-bits/problem)

---

# 3. Linked lists

## 3.1 Fast & Slow Pointers

**Recognize:** cycle detection, middle node, cycle entry, palindrome list, or a node at a relative position.

**Key variants:** slow moves 1, fast moves 2; dummy node + gap of `k`; split at midpoint.

**Practice**
- LeetCode: [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/), [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/), [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)
- GFG: [Detect Loop](https://www.geeksforgeeks.org/problems/detect-loop-in-linked-list/1), [Linked List practice](https://www.geeksforgeeks.org/explore?page=1&category=linked-list)
- HackerRank: [Cycle Detection](https://www.hackerrank.com/challenges/detect-whether-a-linked-list-contains-a-cycle/problem), [Data Structures](https://www.hackerrank.com/domains/data-structures)

## 3.2 Reversal, Dummy Node and Pointer Rewiring

**Recognize:** reverse list / K-group, merge lists, remove Nth from end, partition list, reorder list.

**Advanced technique:** draw `prev`, `curr`, `next` before changing links. A dummy node simplifies head deletion/insertion edge cases.

**Practice**
- LeetCode: [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/), [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/), [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/), [Remove Nth Node From End](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)
- GFG: [Reverse a Linked List](https://www.geeksforgeeks.org/problems/reverse-a-linked-list/1), [Merge two sorted linked lists](https://www.geeksforgeeks.org/problems/merge-two-sorted-linked-lists/1)
- HackerRank: [Reverse a linked list](https://www.hackerrank.com/challenges/reverse-a-linked-list/problem), [Insert a node at a specific position](https://www.hackerrank.com/challenges/insert-a-node-at-a-specific-position-in-a-linked-list/problem)

## 3.3 LRU / LFU Design Pattern

**Recognize:** cache with `O(1)` get/put and eviction by recency or frequency.

**Combination:** hashmap + doubly linked list for LRU; LFU usually adds frequency buckets and linked lists.

**Practice**
- LeetCode: [LRU Cache](https://leetcode.com/problems/lru-cache/), [LFU Cache](https://leetcode.com/problems/lfu-cache/)
- GFG: [LRU Cache](https://www.geeksforgeeks.org/problems/lru-cache/1), [Design data structures practice](https://www.geeksforgeeks.org/explore)
- HackerRank: [Data Structures domain](https://www.hackerrank.com/domains/data-structures), [Interview Preparation Kit](https://www.hackerrank.com/interview/interview-preparation-kit)

---

# 4. Trees and BSTs

## 4.1 DFS Traversals and Recursion

**Recognize:** path, height, depth, subtree, ancestor, diameter, root-to-leaf conditions.

- Preorder: process node before children.
- Inorder: left, node, right; sorted order for a BST.
- Postorder: children before node; useful for bottom-up values.
- Top-down DFS: pass information down.
- Bottom-up DFS: return information upward.

**Practice**
- LeetCode: [Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/), [Maximum Depth](https://leetcode.com/problems/maximum-depth-of-binary-tree/), [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/), [Path Sum](https://leetcode.com/problems/path-sum/)
- GFG: [Tree practice](https://www.geeksforgeeks.org/explore?page=1&category=tree), [Height of Binary Tree](https://www.geeksforgeeks.org/problems/height-of-binary-tree/1)
- HackerRank: [Tree: Height of a Binary Tree](https://www.hackerrank.com/challenges/tree-height-of-a-binary-tree/problem), [Trees](https://www.hackerrank.com/domains/data-structures)

## 4.2 BFS / Level Order

**Recognize:** level, zigzag, side view, minimum depth, nearest node, level width, distance in an unweighted tree.

**Complexity:** `O(n)` time and up to `O(width)` queue space.

**Practice**
- LeetCode: [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/), [Binary Tree Zigzag Level Order](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/), [Minimum Depth](https://leetcode.com/problems/minimum-depth-of-binary-tree/)
- GFG: [Level Order Traversal](https://www.geeksforgeeks.org/problems/level-order-traversal/1), [Tree practice](https://www.geeksforgeeks.org/explore?page=1&category=tree)
- HackerRank: [Tree: Level Order Traversal](https://www.hackerrank.com/challenges/tree-level-order-traversal/problem)

## 4.3 BST Search, Validation and Ordered Operations

**Recognize:** ordered tree, predecessor/successor, kth smallest, range sum, insert/delete, validate BST.

**Key invariant:** every node's entire left subtree is smaller and entire right subtree is larger (or follow the problem's duplicate policy).

**Practice**
- LeetCode: [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/), [Kth Smallest in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/), [Lowest Common Ancestor of a BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)
- GFG: [BST practice](https://www.geeksforgeeks.org/explore?page=1&category=binary-search-tree), [Check for BST](https://www.geeksforgeeks.org/problems/check-for-bst/1)
- HackerRank: [Is This a Binary Search Tree?](https://www.hackerrank.com/challenges/is-binary-search-tree/problem)

## 4.4 LCA, Tree Diameter and Rerooting

**Recognize:** common ancestor, distance between nodes, farthest pair, answer for every possible root.

**Advanced:** binary lifting for many LCA queries (`O(n log n)` preprocessing, `O(log n)` per query); reroot DP for all-root answers; Euler tour + RMQ alternative.

**Practice**
- LeetCode: [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/), [Tree Diameter](https://leetcode.com/problems/tree-diameter/)
- GFG: [LCA in a Binary Tree](https://www.geeksforgeeks.org/problems/lowest-common-ancestor-in-a-binary-tree/1), [Tree practice](https://www.geeksforgeeks.org/explore?page=1&category=tree)
- HackerRank: [Tree: Is This a Binary Search Tree?](https://www.hackerrank.com/challenges/is-binary-search-tree/problem), [Trees domain](https://www.hackerrank.com/domains/data-structures)

## 4.5 Tree DP

**Recognize:** optimize/count using information from child subtrees; choose/not choose nodes; maximum independent set; path values.

**Typical state:** `dp[node][state]` or return a small tuple of values from each subtree.

**Practice**
- LeetCode: [House Robber III](https://leetcode.com/problems/house-robber-iii/), [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)
- GFG: [Tree practice](https://www.geeksforgeeks.org/explore?page=1&category=tree), [DP practice](https://www.geeksforgeeks.org/explore?page=1&category=dynamic-programming)
- HackerRank: [Kingdom Division](https://www.hackerrank.com/challenges/kingdom-division/problem), [Dynamic Programming](https://www.hackerrank.com/domains/algorithms)

---

# 5. Graphs and grids

## 5.1 DFS / BFS / Flood Fill / Connected Components

**Recognize:** reachability, islands, components, grid regions, infection spread, minimum moves in an unweighted graph.

```mermaid
flowchart TD
    A[Graph problem] --> B{All edges same cost?}
    B -->|Yes| C{Fewest edges / levels?}
    C -->|Yes| D[BFS]
    C -->|No, explore components / paths| E[DFS or BFS]
    B -->|No| F{Weights non-negative?}
    F -->|Yes| G[Dijkstra]
    F -->|Negative edges possible| H[Bellman-Ford]
```

**Practice**
- LeetCode: [Number of Islands](https://leetcode.com/problems/number-of-islands/), [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/), [Clone Graph](https://leetcode.com/problems/clone-graph/)
- GFG: [Number of Islands](https://www.geeksforgeeks.org/problems/find-the-number-of-islands/1), [Graph practice](https://www.geeksforgeeks.org/explore?page=1&category=graph)
- HackerRank: [Connected Cells in a Grid](https://www.hackerrank.com/challenges/connected-cell-in-a-grid/problem), [BFS: Shortest Reach](https://www.hackerrank.com/challenges/bfsshortreach/problem)

## 5.2 Topological Sort and DAG DP

**Recognize:** prerequisites, dependencies, build order, course schedule, task ordering, detect cycle in directed graph.

**Two implementations:** Kahn's algorithm (indegree + queue) and DFS postorder. A topological ordering exists only for a DAG.

**DAG DP:** process nodes in topological order to compute longest/shortest paths or counts.

**Practice**
- LeetCode: [Course Schedule](https://leetcode.com/problems/course-schedule/), [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/), [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)
- GFG: [Topological Sort](https://www.geeksforgeeks.org/problems/topological-sort/1), [Graph practice](https://www.geeksforgeeks.org/explore?page=1&category=graph)
- HackerRank: [The Story of a Tree](https://www.hackerrank.com/challenges/the-story-of-a-tree/problem), [Graph Theory](https://www.hackerrank.com/domains/algorithms)

## 5.3 Shortest Path Algorithms

| Graph condition | Algorithm | Typical complexity |
|---|---|---|
| Unweighted | BFS | `O(V+E)` |
| Nonnegative weights | Dijkstra + heap | `O((V+E) log V)` |
| Negative edges, no reachable negative cycle | Bellman-Ford | `O(VE)` |
| All-pairs shortest paths | Floyd-Warshall | `O(V^3)` |
| DAG | Topological relaxation | `O(V+E)` |

**Trap:** Dijkstra is not correct with negative edge weights. For 0/1 weights, use 0-1 BFS with a deque.

**Practice**
- LeetCode: [Network Delay Time](https://leetcode.com/problems/network-delay-time/), [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/), [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)
- GFG: [Dijkstra](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1), [Shortest path in DAG](https://www.geeksforgeeks.org/problems/shortest-path-in-undirected-graph/1)
- HackerRank: [Dijkstra: Shortest Reach 2](https://www.hackerrank.com/challenges/dijkstrashortreach/problem), [BFS: Shortest Reach](https://www.hackerrank.com/challenges/bfsshortreach/problem)

## 5.4 Disjoint Set Union (Union-Find)

**Recognize:** connectivity after unions, merging groups, redundant edge/cycle in undirected graph, Kruskal MST.

**Optimizations:** path compression + union by size/rank; nearly constant amortized operation time.

**Practice**
- LeetCode: [Number of Provinces](https://leetcode.com/problems/number-of-provinces/), [Redundant Connection](https://leetcode.com/problems/redundant-connection/), [Accounts Merge](https://leetcode.com/problems/accounts-merge/)
- GFG: [Disjoint Set Union](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1), [Graph practice](https://www.geeksforgeeks.org/explore?page=1&category=graph)
- HackerRank: [Merging Communities](https://www.hackerrank.com/challenges/merging-communities/problem), [Components in a Graph](https://www.hackerrank.com/challenges/components-in-graph/problem)

## 5.5 Minimum Spanning Tree

**Recognize:** connect all vertices with minimum total edge weight; network wiring; minimum-cost connectivity.

- Kruskal: sort edges + DSU.
- Prim: grow one connected tree using a min-heap.
- MST is not the same as a shortest-path tree.

**Practice**
- LeetCode: [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/)
- GFG: [Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1), [Graph practice](https://www.geeksforgeeks.org/explore?page=1&category=graph)
- HackerRank: [Kruskal (MST): Really Special Subtree](https://www.hackerrank.com/challenges/kruskalmstrsub/problem), [Prim's (MST): Special Subtree](https://www.hackerrank.com/challenges/primsmstsub/problem)

## 5.6 Advanced graph patterns

- **Strongly Connected Components:** Kosaraju / Tarjan; directed mutual reachability.
- **Bridges and articulation points:** critical edges/vertices whose removal disconnects graph.
- **Bipartite checking:** 2-coloring by BFS/DFS.
- **Multi-source BFS:** many starting points spread simultaneously.
- **0-1 BFS:** edge weights only 0 or 1.
- **Bidirectional BFS:** shortest path between one source and one target in suitable large unweighted graphs.
- **Euler path/circuit:** use every edge exactly once.
- **Bridges + DSU / offline connectivity:** combine graph structure and query order.

Practice starting points:
- LeetCode: [Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/), [Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/), [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/)
- GFG: [Graph practice](https://www.geeksforgeeks.org/explore?page=1&category=graph)
- HackerRank: [Journey to the Moon](https://www.hackerrank.com/challenges/journey-to-the-moon/problem), [Even Tree](https://www.hackerrank.com/challenges/even-tree/problem)

---

# 6. Recursion, backtracking and divide & conquer

## 6.1 Choose–Explore–Unchoose (Backtracking)

**Recognize:** generate all subsets/permutations/combinations; all valid arrangements; constraints checked while constructing an answer.

```mermaid
flowchart TD
    A[Enter state] --> B{Complete solution?}
    B -->|Yes| C[Record solution]
    B -->|No| D[Choose candidate]
    D --> E{Candidate valid?}
    E -->|No| F[Skip / prune]
    E -->|Yes| G[Apply choice]
    G --> H[Recursive call]
    H --> I[Undo choice]
    I --> D
```

**Subpatterns:** subsets; permutations; combination sum; palindrome partitioning; N-Queens; Sudoku; word search; constraint propagation; branch and bound.

**Trap:** distinguish combinations (order does not matter) from permutations (order matters). Avoid duplicate outputs by sorting and skipping equal choices at the same recursion depth.

**Practice**
- LeetCode: [Subsets](https://leetcode.com/problems/subsets/), [Permutations](https://leetcode.com/problems/permutations/), [Combination Sum](https://leetcode.com/problems/combination-sum/), [N-Queens](https://leetcode.com/problems/n-queens/), [Word Search](https://leetcode.com/problems/word-search/)
- GFG: [N-Queen Problem](https://www.geeksforgeeks.org/problems/n-queen-problem/1), [Backtracking practice](https://www.geeksforgeeks.org/explore?page=1&category=backtracking)
- HackerRank: [Crossword Puzzle](https://www.hackerrank.com/challenges/crossword-puzzle/problem), [Recursion](https://www.hackerrank.com/domains/algorithms)

## 6.2 Divide and Conquer

**Recognize:** split into independent subproblems, solve recursively, combine results.

**Examples:** merge sort, quicksort, binary search, count inversions, closest pair of points, divide-and-conquer DP optimizations (advanced).

**Distinguish from DP:** independent subproblems usually indicate divide and conquer; overlapping repeated states indicate DP/memoization.

**Practice**
- LeetCode: [Sort an Array](https://leetcode.com/problems/sort-an-array/), [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/), [Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/)
- GFG: [Count Inversions](https://www.geeksforgeeks.org/problems/inversion-of-array-1587115620/1), [Sorting practice](https://www.geeksforgeeks.org/explore?page=1&category=sorting)
- HackerRank: [Merge Sort: Counting Inversions](https://www.hackerrank.com/challenges/ctci-merge-sort/problem), [Sorting](https://www.hackerrank.com/domains/algorithms)

---

# 7. Dynamic Programming: identify the state first

## 7.1 DP recognition checklist

A problem is a DP candidate when:
- a state can represent the remaining/summarized problem;
- states repeat or subproblems overlap;
- an optimal answer can be built from smaller state answers (optimal substructure).

**Do not call every recursion DP.** If subproblems are independent, divide and conquer may be enough. If every valid construction must be printed, backtracking is often the right model.

```mermaid
flowchart TD
    A[Can I define a state?] -->|No| B[Not a DP formulation yet]
    A -->|Yes| C[Do states repeat?]
    C -->|No| D[Recursion / Divide and Conquer]
    C -->|Yes| E[DP candidate]
    E --> F{What defines the state?}
    F -->|Index| G[1D / Linear DP]
    F -->|Index + capacity| H[Knapsack DP]
    F -->|Two strings / indices| I[String DP]
    F -->|Left + right boundary| J[Interval DP]
    F -->|Row + column| K[Grid DP]
    F -->|Tree node + state| L[Tree DP]
    F -->|Bitmask| M[Bitmask DP]
    F -->|Digit position + tightness| N[Digit DP]
```

## 7.2 Linear / 1D DP

**Recognize:** current answer depends on a few previous positions; climbing stairs, house robber, LIS, decode ways.

**Practice**
- LeetCode: [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/), [House Robber](https://leetcode.com/problems/house-robber/), [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)
- GFG: [Geek's Training](https://www.geeksforgeeks.org/problems/geeks-training/1), [DP practice](https://www.geeksforgeeks.org/explore?page=1&category=dynamic-programming)
- HackerRank: [Fibonacci Modified](https://www.hackerrank.com/challenges/fibonacci-modified/problem), [Dynamic Programming](https://www.hackerrank.com/domains/algorithms)

## 7.3 0/1 Knapsack, Unbounded Knapsack and Subset DP

**Recognize:** choose/not choose items with capacity, budget, target sum, minimum coins, number of ways.

- 0/1: each item used at most once; iterate capacity downward in 1D compression.
- Unbounded: item can be reused; iteration direction differs.
- Subset sum / partition / target sum are knapsack relatives.
- Count ways and minimize cost are different DP objectives; initialize accordingly.

**Practice**
- LeetCode: [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/), [Target Sum](https://leetcode.com/problems/target-sum/), [Coin Change](https://leetcode.com/problems/coin-change/), [Coin Change II](https://leetcode.com/problems/coin-change-ii/)
- GFG: [0 - 1 Knapsack](https://www.geeksforgeeks.org/problems/0-1-knapsack-problem0945/1), [Coin Change](https://www.geeksforgeeks.org/problems/coin-change2448/1)
- HackerRank: [The Coin Change Problem](https://www.hackerrank.com/challenges/coin-change/problem), [Knapsack](https://www.hackerrank.com/challenges/unbounded-knapsack/problem)

## 7.4 Grid DP

**Recognize:** paths from top-left to bottom-right, obstacles, minimum/maximum path cost, movement restrictions.

**Practice**
- LeetCode: [Unique Paths](https://leetcode.com/problems/unique-paths/), [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/), [Dungeon Game](https://leetcode.com/problems/dungeon-game/)
- GFG: [Paths in Matrix](https://www.geeksforgeeks.org/problems/number-of-paths-in-a-matrix-with-k-coins/1), [DP practice](https://www.geeksforgeeks.org/explore?page=1&category=dynamic-programming)
- HackerRank: [Sam and Substrings](https://www.hackerrank.com/challenges/sam-and-substrings/problem), [DP domain](https://www.hackerrank.com/domains/algorithms)

## 7.5 String DP: LCS, Edit Distance and Palindromes

**Recognize:** two strings with insert/delete/replace/match operations, common subsequence, wildcard matching, palindrome subsequence.

**Typical state:** `dp[i][j]` describes prefixes of two strings or a substring interval.

**Practice**
- LeetCode: [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/), [Edit Distance](https://leetcode.com/problems/edit-distance/), [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/), [Wildcard Matching](https://leetcode.com/problems/wildcard-matching/)
- GFG: [Longest Common Subsequence](https://www.geeksforgeeks.org/problems/longest-common-subsequence-1587115620/1), [Edit Distance](https://www.geeksforgeeks.org/problems/edit-distance3702/1)
- HackerRank: [Common Child](https://www.hackerrank.com/challenges/common-child/problem), [Abbreviation](https://www.hackerrank.com/challenges/abbr/problem)

## 7.6 Interval / Partition DP

**Recognize:** split an interval at every possible `k`; matrix chain multiplication; burst balloons; merge cost; palindrome partition.

**Typical state:** `dp[l][r]`; transition loops over split point `k`.

**Complexity:** commonly `O(n^3)` time and `O(n^2)` space.

**Practice**
- LeetCode: [Burst Balloons](https://leetcode.com/problems/burst-balloons/), [Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/), [Palindrome Partitioning II](https://leetcode.com/problems/palindrome-partitioning-ii/)
- GFG: [Matrix Chain Multiplication](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1), [DP practice](https://www.geeksforgeeks.org/explore?page=1&category=dynamic-programming)
- HackerRank: [Play with words](https://www.hackerrank.com/challenges/play-with-words/problem), [DP domain](https://www.hackerrank.com/domains/algorithms)

## 7.7 Bitmask DP

**Recognize:** small `n` (often up to around 20); visit/assign/select a subset; state includes which items are already used.

**Typical state:** `dp[mask][last]`; transitions add one unused element.

**Practice**
- LeetCode: [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/), [Minimum XOR Sum of Two Arrays](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/)
- GFG: [DP practice](https://www.geeksforgeeks.org/explore?page=1&category=dynamic-programming), [Bit Magic practice](https://www.geeksforgeeks.org/explore?page=1&category=bit-magic)
- HackerRank: [Travel around the world](https://www.hackerrank.com/challenges/travel-around-the-world/problem), [Advanced problem solving](https://www.hackerrank.com/skills-directory/problem_solving_advanced)

## 7.8 Digit DP

**Recognize:** count numbers in `[L,R]` satisfying digit restrictions, digit sum, no adjacent equal digits, bounded occurrences.

**Typical state:** position, tight flag, started flag, and problem-specific digit state.

**Practice**
- LeetCode: [Numbers At Most N Given Digit Set](https://leetcode.com/problems/numbers-at-most-n-given-digit-set/), [Count of Integers](https://leetcode.com/problems/count-of-integers/)
- GFG: [Dynamic Programming practice](https://www.geeksforgeeks.org/explore?page=1&category=dynamic-programming)
- HackerRank: [Decibinary Numbers](https://www.hackerrank.com/challenges/decibinary-numbers/problem)

## 7.9 DP optimization patterns

- Memoization → tabulation → rolling array.
- State compression when only previous rows/states are needed.
- Monotonic queue optimization for transitions over a sliding range.
- Divide-and-conquer optimization when transition argmins are monotonic.
- Convex Hull Trick / Li Chao Tree for suitable linear-function transitions.
- Knuth optimization for specific interval DP conditions.
- SOS DP for subset aggregation.

Do not apply an optimization just because it sounds advanced: first prove its required mathematical property.

---

# 8. Greedy algorithms

## 8.1 Greedy choice + proof

**Recognize:** choose the locally best option and never revisit it; intervals, scheduling, resource allocation, Huffman coding, jump reachability.

**Required proof techniques**
- Exchange argument.
- Staying-ahead argument.
- Cut property (MST).
- Matroid structure (advanced).
- Greedy stays optimal under a precise invariant.

**Trap:** a greedy-looking problem may require DP. Coin change is not greedy for arbitrary denominations.

**Practice**
- LeetCode: [Jump Game](https://leetcode.com/problems/jump-game/), [Jump Game II](https://leetcode.com/problems/jump-game-ii/), [Gas Station](https://leetcode.com/problems/gas-station/), [Task Scheduler](https://leetcode.com/problems/task-scheduler/)
- GFG: [N Meetings in One Room](https://www.geeksforgeeks.org/problems/n-meetings-in-one-room-1587115620/1), [Greedy practice](https://www.geeksforgeeks.org/explore?page=1&category=greedy)
- HackerRank: [Greedy Florist](https://www.hackerrank.com/challenges/greedy-florist/problem), [Max Min](https://www.hackerrank.com/challenges/angry-children/problem)

## 8.2 Interval scheduling and resource allocation

**Recognize:** maximum non-overlapping activities, minimum rooms/platforms, tasks with deadlines, event selection.

**Useful choices:** earliest finishing time for maximum compatible intervals; min-heap of end times for room allocation; sort events and maintain feasible candidates.

**Practice**
- LeetCode: [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/), [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/), [Maximum Number of Events That Can Be Attended](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended/)
- GFG: [N Meetings in One Room](https://www.geeksforgeeks.org/problems/n-meetings-in-one-room-1587115620/1), [Greedy practice](https://www.geeksforgeeks.org/explore?page=1&category=greedy)
- HackerRank: [Priyanka and Toys](https://www.hackerrank.com/challenges/priyanka-and-toys/problem), [Greedy Algorithms](https://www.hackerrank.com/domains/algorithms)

---

# 9. Tries and string matching

## 9.1 Trie / Prefix Tree

**Recognize:** autocomplete, starts-with queries, dictionary prefix, many words sharing prefixes, word search with a dictionary.

**Advanced:** counted trie, deletion, wildcard search, bitwise trie for maximum XOR.

**Practice**
- LeetCode: [Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/), [Word Search II](https://leetcode.com/problems/word-search-ii/), [Maximum XOR](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/)
- GFG: [Trie practice](https://www.geeksforgeeks.org/explore?page=1&category=trie), [Implement Trie](https://www.geeksforgeeks.org/problems/trie-insert-and-search0651/1)
- HackerRank: [Contacts](https://www.hackerrank.com/challenges/contacts/problem), [Data Structures](https://www.hackerrank.com/domains/data-structures)

## 9.2 KMP, Z Algorithm, Rabin–Karp and Rolling Hash

**Recognize:** pattern matching in a string, repeated substring, prefix/suffix borders, many pattern comparisons.

- KMP: prefix-function/LPS avoids rechecking matched characters.
- Z algorithm: longest substring starting at each position that matches the prefix.
- Rabin–Karp: rolling hash; verify matches when collision risk matters.
- Rolling hash: compare substring fingerprints efficiently; use robust hashing/moduli.

**Practice**
- LeetCode: [Find the Index of the First Occurrence](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/), [Repeated Substring Pattern](https://leetcode.com/problems/repeated-substring-pattern/), [Longest Happy Prefix](https://leetcode.com/problems/longest-happy-prefix/)
- GFG: [KMP Algorithm](https://www.geeksforgeeks.org/problems/search-pattern0205/1), [String practice](https://www.geeksforgeeks.org/explore?page=1&category=strings)
- HackerRank: [String Similarity](https://www.hackerrank.com/challenges/string-similarity/problem), [Find Strings](https://www.hackerrank.com/challenges/find-strings/problem)

## 9.3 Manacher and advanced palindrome processing

**Recognize:** longest palindromic substring at large input sizes; need all palindrome radii in linear time.

**Practice**
- LeetCode: [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/), [Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs/)
- GFG: [Longest Palindrome in a String](https://www.geeksforgeeks.org/problems/longest-palindrome-in-a-string3411/1), [String practice](https://www.geeksforgeeks.org/explore?page=1&category=strings)
- HackerRank: [Maximum Palindromes](https://www.hackerrank.com/challenges/maximum-palindromes/problem), [Strings](https://www.hackerrank.com/domains/algorithms)

---

# 10. Range-query data structures

## 10.1 Fenwick Tree / Binary Indexed Tree

**Recognize:** dynamic prefix sums, point updates + prefix/range queries, inversion counting, frequency order statistics.

**Complexity:** update/query `O(log n)`, memory `O(n)`.

**Practice**
- LeetCode: [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/), [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/)
- GFG: [Fenwick Tree practice](https://www.geeksforgeeks.org/binary-indexed-tree-or-fenwick-tree-2/), [Segment Tree topic practice](https://www.geeksforgeeks.org/explore?page=1&category=segment-tree)
- HackerRank: [Array Manipulation](https://www.hackerrank.com/challenges/crush/problem), [Data Structures](https://www.hackerrank.com/domains/data-structures)

## 10.2 Segment Tree and Lazy Propagation

**Recognize:** range query + updates; sum/min/max/gcd over intervals; updates affect many elements.

- Basic segment tree: `O(log n)` point update and range query.
- Lazy propagation: defer range updates to descendants.
- Merge-sort tree: range count/order queries.
- Persistent segment tree: query historical versions.
- Iterative segment tree: compact implementation.

**Practice**
- LeetCode: [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/), [My Calendar III](https://leetcode.com/problems/my-calendar-iii/)
- GFG: [Segment Tree practice](https://www.geeksforgeeks.org/explore?page=1&category=segment-tree), [Range Minimum Query](https://www.geeksforgeeks.org/problems/range-minimum-query/1)
- HackerRank: [Direct Connections](https://www.hackerrank.com/challenges/direct-connections/problem), [Advanced problem solving](https://www.hackerrank.com/skills-directory/problem_solving_advanced)

## 10.3 Sparse Table

**Recognize:** static array, many range min/max/gcd queries, no updates.

**Complexity:** `O(n log n)` preprocessing; `O(1)` query for idempotent operations such as min/max/gcd; sum needs a different approach or overlapping-block handling is not valid.

**Practice**
- LeetCode: [Range Minimum Query concepts via problems](https://leetcode.com/tag/range-query/)
- GFG: [Sparse Table](https://www.geeksforgeeks.org/sparse-table/), [Range Query practice](https://www.geeksforgeeks.org/explore)
- HackerRank: [Algorithms domain](https://www.hackerrank.com/domains/algorithms)

---

# 11. Mathematics and number theory patterns

## 11.1 GCD, LCM, Euclidean Algorithm and Modular Arithmetic

**Recognize:** divisibility, common periods, coprime values, modular counts, large multiplication under modulus.

**Advanced:** extended Euclid, modular inverse, fast exponentiation, Chinese Remainder Theorem.

**Practice**
- LeetCode: [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/), [Count Operations to Obtain Zero](https://leetcode.com/problems/count-operations-to-obtain-zero/)
- GFG: [Mathematics practice](https://www.geeksforgeeks.org/explore?page=1&category=mathematics), [Modular Exponentiation](https://www.geeksforgeeks.org/problems/modular-exponentiation-for-large-numbers5537/1)
- HackerRank: [Sherlock and GCD](https://www.hackerrank.com/challenges/sherlock-and-gcd/problem), [Algorithms](https://www.hackerrank.com/domains/algorithms)

## 11.2 Sieve, Prime Factorization and Combinatorics

**Recognize:** many prime queries, factor counts, divisors, combinations/permutations, factorial modulo prime.

**Subpatterns:** Sieve of Eratosthenes; smallest prime factor sieve; fast power; nCr precomputation; inclusion-exclusion.

**Practice**
- LeetCode: [Count Primes](https://leetcode.com/problems/count-primes/), [Factorial Trailing Zeroes](https://leetcode.com/problems/factorial-trailing-zeroes/)
- GFG: [Sieve of Eratosthenes](https://www.geeksforgeeks.org/problems/sieve-of-eratosthenes5242/1), [Mathematics practice](https://www.geeksforgeeks.org/explore?page=1&category=mathematics)
- HackerRank: [Sherlock and The Beast](https://www.hackerrank.com/challenges/sherlock-and-the-beast/problem), [Project Euler+](https://www.hackerrank.com/contests/projecteuler/challenges)

---

# 12. Advanced / specialized patterns to recognize

| Pattern | Trigger | First technique to investigate |
|---|---|---|
| Meet in the Middle | `n` around 35–45; `2^n` too large but two halves manageable | Enumerate halves + sort/hash |
| Mo's Algorithm | Offline range queries; no easy online structure | Sort queries by blocks |
| Offline Queries | Query order can be rearranged | Sort by threshold/time + DSU/Fenwick |
| Coordinate Compression | Huge values but only relative order matters | Sort unique values → compressed indices |
| Small-to-Large Merging | Merge data from child subtrees | Merge smaller container into larger |
| DSU on Tree | Many subtree frequency queries | Sack technique |
| Heavy-Light Decomposition | Path queries/updates on trees | Decompose paths into chains + segment tree |
| Euler Tour + LCA | Subtree queries / ancestor queries | Flatten tree; Fenwick or RMQ |
| Centroid Decomposition | Distance queries across tree | Recursively split around centroid |
| A* Search | Shortest path with useful heuristic | Priority queue + admissible heuristic |
| Min-Cost Max-Flow | Flow with costs | Residual graph + shortest augmenting paths |
| Max Flow / Min Cut | Capacity constraints / assignment | Dinic or other flow algorithm |
| Convex Hull Trick | DP transition is min/max of lines | Maintain lower/upper hull |
| Li Chao Tree | Dynamic line insertion + point query | Segment tree over functions |
| FFT / NTT | Large polynomial/convolution multiplication | Transform → pointwise multiply → inverse |
| Geometry Sweep Line | Events over coordinates, intersections | Sort events + active set |
| Reservoir Sampling | Random sample from unknown-length stream | Online probability replacement |
| Randomized Algorithms | Expected performance or sampling | Random pivot/hash/sampling |
| Game DP / Sprague-Grundy | Two-player impartial games | Winning/losing states, mex |
| State Machine DP | Buy/sell/hold/transaction states | DP over finite states |

For these, use problem constraints and mathematical structure before selecting an implementation. Many are advanced because they require a proof or a specialized invariant, not just memorizing code.

---

# 13. Brute-force-to-optimized pattern recognition

| Brute-force observation | Possible optimization |
|---|---|
| Compare every pair | Hash map, sorting + two pointers |
| Recompute each subarray sum | Prefix sum |
| Recompute every window | Sliding window / deque |
| Scan right for next greater each time | Monotonic stack |
| Sort entire data just to get K best | Heap / Quickselect |
| Recalculate same recursive state | Memoization / DP |
| Try every path in an unweighted graph to find shortest | BFS |
| Repeatedly merge/check components | DSU |
| Scan all values for each range query | Prefix sum / Fenwick / Segment tree |
| Repeatedly search common prefixes | Trie |
| Check all interval pairs | Sort + sweep line |
| Explore all subsets for small n | Bitmask DP / meet-in-the-middle |
| Try every answer value | Binary search on answer if feasibility is monotonic |

## Complexity transformation examples

| Brute force | Optimized pattern | Typical improvement |
|---|---|---|
| Two Sum `O(n²)` | Hash map `O(n)` average | Quadratic → linear |
| Max sum fixed window `O(nk)` | Sliding window `O(n)` | Remove repeated window work |
| Subarray sum query `O(n)` each | Prefix sum `O(1)` each after preprocessing | Query acceleration |
| Next greater `O(n²)` | Monotonic stack `O(n)` | Each index pushed/popped once |
| Top K via full sort `O(n log n)` | Heap `O(n log k)` | Useful when `k` is small |
| Repeated recursive Fibonacci | DP `O(n)` | Reuse repeated states |
| Unweighted shortest path by enumerating paths | BFS `O(V+E)` | Level-order exploration |

---

# 14. Common confusion pairs — interview traps

| Confusion | Correct distinction |
|---|---|
| Sliding Window vs Prefix Sum | Window needs a maintainable contiguous range; prefix sums handle arbitrary range sums and negative-value exact-sum counting |
| Two Pointers vs Hash Map | Sorted/order structure often enables pointers; unsorted complement lookup often uses hashing |
| Monotonic Stack vs Heap | Nearest greater/smaller boundary → stack; global best/top K → heap |
| Stack vs Queue | LIFO history/nearest dependency → stack; FIFO level processing → queue |
| BFS vs Dijkstra | Equal edge cost → BFS; nonnegative variable weights → Dijkstra |
| DFS vs Backtracking | DFS explores graph/tree states; backtracking constructs choices and undoes them |
| Backtracking vs DP | Enumerate all solutions → backtracking; reuse repeated states to count/optimize → DP |
| Greedy vs DP | Greedy needs a proof that a local choice is safe; DP compares alternatives across states |
| Divide & Conquer vs DP | Independent subproblems → D&C; overlapping states → DP |
| Fenwick vs Segment Tree | Prefix/range sum with simple updates → Fenwick; richer operations/range updates → segment tree |
| Trie vs Hash Map | Prefix queries → Trie; exact-key lookup → Hash Map |
| Dijkstra vs Bellman-Ford | Dijkstra requires nonnegative weights; Bellman-Ford supports negative edges and detects reachable negative cycles |
| MST vs shortest path tree | MST minimizes total tree edge weight; shortest path tree minimizes source-to-node distances |
| Subsequence vs Subarray | Subarray is contiguous; subsequence preserves order but may skip elements |
| Combination vs Permutation | Combination ignores order; permutation treats order as meaningful |

---

# 15. A reusable C++ problem-solving checklist

Before coding, write these down:

```text
Input structure:
Output required:
Constraints:
Brute force:
Repeated work:
Candidate pattern:
Invariant / state:
Why it is correct:
Time complexity:
Space complexity:
Edge cases:
```

### C++ implementation reminders

- Use `long long` for sums/products when constraints may overflow `int`.
- Use `const auto&` when iterating large objects without modifying them.
- Prefer `vector<int>`, `queue<int>`, `stack<int>`, `deque<int>`, `priority_queue`.
- For min-heap: `priority_queue<int, vector<int>, greater<int>>`.
- Avoid invalid references/iterators after erasing from containers.
- For recursion, estimate maximum depth; use iterative DFS if stack depth may be unsafe.
- Use `visited` state carefully: graph DFS often needs `unvisited/visiting/visited` for directed cycle detection.
- Use `long long` for modular multiplication only when safe; otherwise use wider multiplication techniques.
- Test empty input, one element, duplicates, all-negative values, overflow boundaries, and maximum constraints.

---

# 16. Structured practice plan

Do not solve random questions. Master a pattern, then mix it with another pattern.

| Stage | Focus | Target |
|---|---|---:|
| 1 | Arrays, hashing, two pointers | 20 |
| 2 | Sliding window, prefix sum, Kadane | 15 |
| 3 | Binary search, sorting, intervals | 15 |
| 4 | Stack, monotonic stack/queue, heap | 20 |
| 5 | Linked list, recursion, backtracking | 15 |
| 6 | Trees, BST, tree DP | 20 |
| 7 | Graph BFS/DFS, DSU, topo, shortest path, MST | 25 |
| 8 | 1D/2D DP, knapsack, string DP, interval DP | 25 |
| 9 | Trie, KMP, Fenwick, segment tree, bitmask | 15 |
| 10 | Mixed timed interview sets | 20 |

**For each problem:** attempt independently, write brute force, identify the bottleneck, implement the optimized pattern, then revisit after 2–7 days. Track whether you recognized the pattern without hints.

## Platform-wide practice hubs

- [LeetCode Problemset](https://leetcode.com/problemset/)
- [GeeksforGeeks Practice](https://www.geeksforgeeks.org/practice-problems)
- [GFG 160 curated DSA practice](https://www.geeksforgeeks.org/explore)
- [HackerRank Interview Preparation Kit](https://www.hackerrank.com/interview/interview-preparation-kit)
- [HackerRank Algorithms](https://www.hackerrank.com/domains/algorithms)
- [HackerRank Data Structures](https://www.hackerrank.com/domains/data-structures)
- [HackerRank Advanced Problem Solving](https://www.hackerrank.com/skills-directory/problem_solving_advanced)

> **Link note:** LeetCode links point to named problems. GFG and HackerRank links include named problems where a stable direct problem URL is available, plus topic practice hubs where they provide a better maintained collection. If a platform changes a slug, use its search box with the problem title.

---

# 17. Final interview recognition cheat sheet

- **Contiguous + fixed size** → fixed sliding window.
- **Contiguous + exact sum with negatives** → prefix sum + hashmap.
- **Sorted + pair/triplet** → two pointers.
- **Nearest greater/smaller** → monotonic stack.
- **Window max/min** → monotonic deque.
- **Top K / Kth** → heap or Quickselect.
- **First true / minimum feasible answer** → binary search on answer.
- **Prefix dictionary** → trie.
- **All valid arrangements** → backtracking.
- **Repeated state + optimum/count** → DP.
- **Local choice with proof** → greedy.
- **Unweighted minimum moves** → BFS.
- **Weighted nonnegative shortest path** → Dijkstra.
- **Prerequisites / dependency order** → topological sort.
- **Connectivity merges** → DSU.
- **Minimum-cost connection** → MST.
- **Range queries + updates** → Fenwick / segment tree.
- **Small n + subset state** → bitmask DP / meet in the middle.
- **Large string matching** → KMP / Z / rolling hash.
- **Subtree/path queries** → Euler tour / LCA / HLD depending on operations.

**Final principle:** patterns are hypotheses, not guarantees. Validate the invariant, constraints, edge cases and correctness proof before committing to an algorithm.
