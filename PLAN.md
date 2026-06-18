# LeetCode Plan — Frontend Mid-Level Interview Prep

> Target: Mid-level Frontend / Full-stack engineer interviews
> Language: JavaScript / TypeScript
> Total: ~50 problems across 8 categories

---

## Difficulty Distribution

| Level | Count | Why |
|---|---|---|
| Easy | 20 | Build pattern recognition, get fluent with syntax |
| Medium | 28 | This is what mid-level interviews actually test |
| Hard | 2 | Exposure only — rare in frontend interviews |

---

## Category Breakdown

### 1. Array & Two Pointers — 10 problems
> Builds: index manipulation, in-place operations, sliding window foundation

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 1 | Two Sum | Easy | HashMap lookup |
| 26 | Remove Duplicates from Sorted Array | Easy | Two pointers |
| 27 | Remove Element | Easy | Two pointers |
| 167 | Two Sum II | Easy | Two pointers |
| 11 | Container With Most Water | Medium | Two pointers |
| 15 | 3Sum | Medium | Sort + two pointers |
| 16 | 3Sum Closest | Medium | Sort + two pointers |
| 18 | 4Sum | Medium | Sort + two pointers |
| 31 | Next Permutation | Medium | In-place array |
| 238 | Product of Array Except Self | Medium | Prefix product |

---

### 2. HashMap & Set — 6 problems
> Builds: O(1) lookup thinking, frequency counting, deduplication

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 1 | Two Sum | Easy | Classic HashMap |
| 217 | Contains Duplicate | Easy | Set |
| 242 | Valid Anagram | Easy | Frequency map |
| 49 | Group Anagrams | Medium | HashMap grouping |
| 128 | Longest Consecutive Sequence | Medium | Set lookup |
| 347 | Top K Frequent Elements | Medium | HashMap + sort |

---

### 3. Stack & Queue — 6 problems
> Builds: LIFO/FIFO thinking, bracket matching, monotonic stack

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 20 | Valid Parentheses | Easy | Stack |
| 155 | Min Stack | Easy | Stack with tracking |
| 232 | Implement Queue using Stacks | Easy | Stack simulation |
| 150 | Evaluate Reverse Polish Notation | Medium | Stack |
| 739 | Daily Temperatures | Medium | Monotonic stack |
| 84 | Largest Rectangle in Histogram | Hard | Monotonic stack |

---

### 4. Sliding Window — 5 problems
> Builds: substring/subarray problems, dynamic window size

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 643 | Maximum Average Subarray I | Easy | Fixed window |
| 3 | Longest Substring Without Repeating | Medium | Dynamic window + Set |
| 424 | Longest Repeating Character Replacement | Medium | Window + frequency |
| 567 | Permutation in String | Medium | Fixed window + map |
| 76 | Minimum Window Substring | Hard | Dynamic window |

---

### 5. Linked List — 6 problems
> Builds: pointer manipulation, fast/slow pointers, in-place reversal

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 206 | Reverse Linked List | Easy | Iterative + recursive |
| 21 | Merge Two Sorted Lists | Easy | Two pointers |
| 141 | Linked List Cycle | Easy | Fast/slow pointers |
| 142 | Linked List Cycle II | Medium | Fast/slow pointers |
| 19 | Remove Nth Node From End | Medium | Two pointers |
| 143 | Reorder List | Medium | Find middle + reverse |

---

### 6. Binary Tree / DFS / BFS — 8 problems
> Builds: recursion thinking, tree traversal, level-by-level processing

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 104 | Maximum Depth of Binary Tree | Easy | DFS recursion |
| 226 | Invert Binary Tree | Easy | DFS recursion |
| 543 | Diameter of Binary Tree | Easy | DFS with global var |
| 102 | Binary Tree Level Order Traversal | Medium | BFS queue |
| 200 | Number of Islands | Medium | DFS on grid |
| 133 | Clone Graph | Medium | BFS + HashMap |
| 235 | Lowest Common Ancestor of BST | Medium | BST property |
| 98 | Validate Binary Search Tree | Medium | DFS with bounds |

---

### 7. Dynamic Programming — 6 problems
> Builds: breaking problems into subproblems, memoization

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 70 | Climbing Stairs | Easy | 1D DP |
| 746 | Min Cost Climbing Stairs | Easy | 1D DP |
| 198 | House Robber | Medium | 1D DP |
| 213 | House Robber II | Medium | 1D DP circular |
| 5 | Longest Palindromic Substring | Medium | 2D DP / expand |
| 322 | Coin Change | Medium | 1D DP unbounded |

---

### 8. String — 3 problems
> Builds: string manipulation, pattern matching

| # | Problem | Difficulty | Key Pattern |
|---|---|---|---|
| 125 | Valid Palindrome | Easy | Two pointers |
| 271 | Encode and Decode Strings | Medium | String design |
| 424 | Longest Repeating Character Replacement | Medium | Sliding window |

---

## Suggested Order

```
Week 1 (Days 11-13): Array + HashMap
  → #1, #217, #242, #26, #27, #167

Week 2 (Days 14-16): Stack + Sliding Window
  → #20, #155, #3, #643, #424

Week 3 (Days 17-19): Linked List
  → #206, #21, #141, #142, #19

Week 4 (Days 20-22): Tree DFS/BFS
  → #104, #226, #102, #200, #98

Week 5 (Days 23-25): Dynamic Programming
  → #70, #746, #198, #322

Week 6 (Days 26-28): Medium review + hard exposure
  → #15, #76, #84, #128, #347
```

---

## What Each Category Builds for Frontend Interviews

| Category | Why Frontend Interviewers Ask |
|---|---|
| Array / Two Pointers | DOM list manipulation, virtual list, diff algorithms |
| HashMap | Caching, deduplication, frequency counting in UI logic |
| Stack | Undo/redo, bracket matching, call stack understanding |
| Sliding Window | Performance optimization, debounce/throttle logic |
| Linked List | Understanding JS event loop queue, React fiber architecture |
| Tree / DFS / BFS | DOM tree traversal, component tree, React reconciler |
| Dynamic Programming | Memoization (useMemo), optimization problems |
| String | Input validation, parsing, search |

---

## Progress Tracker

| # | Problem | Category | Difficulty | Status | Date |
|---|---|---|---|---|---|
| 1 | Two Sum | HashMap | Easy | ⬜ | |
| 20 | Valid Parentheses | Stack | Easy | ⬜ | |
| 26 | Remove Duplicates | Array | Easy | ⬜ | |
| 104 | Max Depth of Binary Tree | Tree | Easy | ⬜ | |
| 206 | Reverse Linked List | Linked List | Easy | ⬜ | |
| ... | | | | | |

> ⬜ Not started · 🟡 Attempted · ✅ Solved · 🔁 Need review
