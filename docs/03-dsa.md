# DSA Guide

Product companies paying 25L+ (Freshworks, PayPal, Walmart, Zapier, Atlassian) mostly ask **LeetCode medium**, with an occasional easy-hard. Language: use **TypeScript/JavaScript**, since it's what you're fastest in. Know its pitfalls (below).

## How to practise

1. **Pattern first, not problem count.** For each pattern, solve 3 problems before moving on.
2. Spend at most **25 minutes stuck**, then read the solution and **re-solve it from scratch the next day**.
3. Talk out loud: say the brute force, then the optimisation, then the complexity, *before* coding.
4. Revisit problems on day 3 and day 10 (spaced repetition).
5. Log every miss in the mistake log in [02](02-preparation-plan.md).

## Interview flow (45 minutes)

1. Clarify inputs, constraints, and edge cases (2–3 min).
2. Walk through an example by hand.
3. State the brute force and its complexity.
4. Optimise, and name the pattern you're using.
5. Code cleanly with meaningful names.
6. Dry-run on the example plus one edge case.
7. State the final time and space complexity.

## Core patterns & must-do problems

| Pattern | Problems (LeetCode) |
|---|---|
| Hashing | Two Sum, Group Anagrams, Longest Consecutive Sequence, Subarray Sum Equals K |
| Two pointers | 3Sum, Container With Most Water, Trapping Rain Water |
| Sliding window | Longest Substring Without Repeating, Minimum Window Substring, Permutation in String |
| Stack / monotonic | Valid Parentheses, Daily Temperatures, Largest Rectangle in Histogram, Min Stack |
| Binary search | Search in Rotated Array, Koko Eating Bananas, Find Min in Rotated Array, Median of Two Sorted Arrays |
| Linked list | Reverse List, Merge K Sorted Lists, LRU Cache, Reorder List |
| Trees | Level Order, Validate BST, LCA, Serialize/Deserialize, Diameter |
| Heaps | Top K Frequent, K Closest Points, Find Median from Data Stream, Task Scheduler |
| Graphs | Number of Islands, Clone Graph, Course Schedule I/II, Rotting Oranges, Network Delay Time |
| Union-find | Number of Connected Components, Redundant Connection, Accounts Merge |
| Intervals | Merge Intervals, Insert Interval, Meeting Rooms II, Non-overlapping Intervals |
| Greedy | Jump Game I/II, Gas Station, Partition Labels |
| Backtracking | Subsets, Permutations, Combination Sum, Word Search |
| DP 1D | Climbing Stairs, House Robber I/II, Coin Change, Word Break, LIS |
| DP 2D | Unique Paths, LCS, Edit Distance, Longest Palindromic Substring |
| Tries | Implement Trie, Word Search II, Design Add and Search Words |
| Design-y | LRU Cache, LFU Cache, Time Based Key-Value Store, Design Hit Counter, **Rate limiter** |

Curated lists: **NeetCode 150** (primary), **Blind 75** (revision), plus LeetCode company tags in Week 7.

## TypeScript pitfalls in interviews

- `arr.sort()` sorts **lexicographically**: always use `arr.sort((a, b) => a - b)`.
- JS has no built-in heap. Memorise a small `MinHeap` class (about 30 lines) or ask whether a library is allowed.
- `Array.prototype.shift()` is O(n). For BFS, use an index pointer: `let head = 0; while (head < q.length) q[head++]`.
- Integers above 2^53 lose precision. Use `BigInt` if a problem needs 64-bit values.
- A `Map` keeps insertion order, which is handy for an LRU cache.
- Build a 2D grid with `Array.from({ length: n }, () => Array(m).fill(0))`, not `Array(n).fill([])` (that shares one row reference).

### MinHeap template

```ts
class MinHeap<T> {
  private a: T[] = [];
  constructor(private cmp: (x: T, y: T) => number = (x: any, y: any) => x - y) {}
  size() { return this.a.length; }
  peek() { return this.a[0]; }
  push(v: T) {
    const a = this.a; a.push(v);
    let i = a.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.cmp(a[i], a[p]) >= 0) break;
      [a[i], a[p]] = [a[p], a[i]]; i = p;
    }
  }
  pop(): T | undefined {
    const a = this.a; if (!a.length) return undefined;
    const top = a[0], last = a.pop()!;
    if (a.length) {
      a[0] = last; let i = 0;
      for (;;) {
        const l = 2 * i + 1, r = l + 1; let m = i;
        if (l < a.length && this.cmp(a[l], a[m]) < 0) m = l;
        if (r < a.length && this.cmp(a[r], a[m]) < 0) m = r;
        if (m === i) break;
        [a[i], a[m]] = [a[m], a[i]]; i = m;
      }
    }
    return top;
  }
}
```

## Complexity cheat sheet

| n | Acceptable complexity |
|---|---|
| ≤ 20 | O(2^n), backtracking |
| ≤ 500 | O(n^3) |
| ≤ 5,000 | O(n^2) |
| ≤ 10^6 | O(n log n) |
| ≥ 10^7 | O(n) or O(log n) |
