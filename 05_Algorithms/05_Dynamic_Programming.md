# Dynamic Programming

**Subject:** Algorithms  
**Official GATE CSE Syllabus Scope:** Optimal substructure, overlapping subproblems, LCS, matrix chain multiplication, 0/1 knapsack.

---

## 1. Topic Importance (Overall Topic Overview)
- **GATE CSE Weightage & Role:** Dynamic Programming (DP) is one of the highest-yield areas in **Algorithms** (typically 1–2 questions, 2–4 marks), tested via recurrences, table-filling traces, parenthesization/cost calculations, and paradigm classification.
- **High-Priority Subtopics (in order of GATE frequency):**
  1. **Longest Common Subsequence (LCS)**
  2. **Matrix Chain Multiplication (MCM)**
  3. **0/1 Knapsack & Subset Sum**
  4. **DP Foundations** (Optimal Substructure, Overlapping Subproblems, Memoization vs Tabulation)
  5. *(Connected in Graph Algorithms)* **Floyd-Warshall & Bellman-Ford**
- **Frequently Tested Concepts:**
  - Identifying whether a problem exhibits **Optimal Substructure** and **Overlapping Subproblems**.
  - Writing or completing the **DP recurrence relation** and boundary (base) conditions.
  - Tracing the DP table to compute optimal cost or number of ways.
  - Analyzing **time and space complexity** from state count and transition cost.
- **Prerequisites:**
  - Recursion and recursion trees
  - Asymptotic notation ($O, \Omega, \Theta$) and solving recurrences
  - 1D and 2D arrays

### Subtopic Roadmap
1. **Subtopic 1:** DP Foundations (Optimal Substructure, Overlapping Subproblems, Memoization vs Tabulation) ← *Covered*
2. **Subtopic 2:** Longest Common Subsequence (LCS) ← *Covered*
3. **Subtopic 3:** Matrix Chain Multiplication (MCM) ← *Covered*
4. **Subtopic 4:** 0/1 Knapsack & Subset Sum ← *Covered below*

---

## Subtopic 1: DP Foundations (Optimal Substructure, Overlapping Subproblems & Memoization vs Tabulation)

### 2. Conceptual Teaching

#### What is Dynamic Programming?
In plain terms, **Dynamic Programming = Smart Recursion + Remembering Past Results**.
When a recursive solution breaks a problem into smaller subproblems, it often ends up solving the **exact same subproblem over and over again**. Instead of recomputing it, DP **stores the answer the first time** and reuses it whenever needed.

#### Real-World Analogy
Suppose someone asks you: *"What is $1 + 1 + 1 + 1 + 1$?"*
You count and reply: **$5$**.
Now they write one more `$+ 1$` at the end and ask: *"What is $1 + 1 + 1 + 1 + 1 + 1$?"*
You immediately say **$6$**, because you *remembered* the previous answer `$5$` and added `$1$` instead of recounting from scratch. That is the core idea of DP.

#### Step-by-Step Numerical Example: Fibonacci Numbers
Defined as:
$$F(0) = 0, \quad F(1) = 1, \quad F(n) = F(n-1) + F(n-2) \text{ for } n \ge 2$$

1. **Naive Recursion for $F(5)$:**
   - $F(5)$ calls $F(4)$ and $F(3)$
   - $F(4)$ calls $F(3)$ and $F(2)$
   - Each $F(3)$ calls $F(2)$ and $F(1)$
   - Each $F(2)$ calls $F(1)$ and $F(0)$
   - Count the total function calls for $F(5)$:
     - $F(5)$: 1 time
     - $F(4)$: 1 time
     - $F(3)$: 2 times
     - $F(2)$: 3 times
     - $F(1)$: 5 times
     - $F(0)$: 3 times
     - **Total = 15 calls** for just $n = 5$!
   - Why? The recurrence $T(n) = T(n-1) + T(n-2) + O(1)$ grows exponentially: $T(n) = \Theta(\phi^n)$ where $\phi = \frac{1+\sqrt{5}}{2} \approx 1.618$ (upper-bounded by $O(2^n)$).

2. **Method A — Top-Down DP (Memoization):**
   - Keep the same recursive logic, but store results in a lookup table `memo[0..n]` initialized to `-1`.
   - Before computing $F(k)$, check `if (memo[k] != -1) return memo[k];`.
   - Each distinct state $F(0), F(1), \dots, F(5)$ is computed **only once** (6 states total).
   - Time drops from $O(2^n)$ to **$O(n)$**. Space = $O(n)$ (array + recursion stack).

3. **Method B — Bottom-Up DP (Tabulation):**
   - Fill an array `dp[0..n]` iteratively from the base cases upward:
     - `dp[0] = 0`, `dp[1] = 1`
     - `dp[2] = dp[1] + dp[0] = 1`
     - `dp[3] = dp[2] + dp[1] = 2`
     - `dp[4] = dp[3] + dp[2] = 3`
     - `dp[5] = dp[4] + dp[3] = 5`
   - Time = **$O(n)$**, Space = $O(n)$ (and reducible to **$O(1)$** by storing only the last two values).

#### The Two Essential Properties for Dynamic Programming
A problem is suitable for DP when it satisfies **both**:

1. **Optimal Substructure:**
   - An optimal solution to the overall problem can be constructed from optimal solutions to its subproblems.
   - *Proof check (Shortest Path):* If the shortest path from $u$ to $v$ passes through $w$, then its prefix $u \leadsto w$ must be a shortest path from $u$ to $w$. (If a shorter $u \leadsto w$ existed, substituting it would yield a shorter $u \leadsto v$ path — contradiction!)
   - *Non-example (Longest Simple Path):* Does **not** have optimal substructure, because subpaths must stay vertex-disjoint (cannot share vertices), so combining optimal subpaths can create cycles/repeated vertices.

2. **Overlapping Subproblems:**
   - A recursive algorithm visits the **same subproblems multiple times**.
   - *Contrast with Divide & Conquer (Merge Sort):* Merge Sort splits `[1..8]` into `[1..4]` and `[5..8]` — completely independent halves that never overlap. Storing answers gives no speedup there.

---

### 3. GATE-Level Depth

#### Paradigm Comparison (Divide & Conquer vs. Greedy vs. Dynamic Programming)
| Feature | Divide & Conquer | Greedy | Dynamic Programming |
| :--- | :--- | :--- | :--- |
| Subproblems | Independent (non-overlapping) | 1 subproblem per step | Overlapping subproblems |
| Optimal Substructure needed? | Usually yes | Yes | Yes |
| Greedy Choice Property needed? | No | **Yes** | No |
| Strategy | Split, solve independently, combine | Pick locally best choice immediately | Evaluate all choices, store & reuse results |
| Classic GATE Examples | Merge Sort, Quick Sort, Binary Search | Activity Selection, Huffman, Dijkstra, Prim/Kruskal | LCS, MCM, 0/1 Knapsack, Floyd-Warshall |

#### General DP Complexity Formula
$$\text{Time Complexity} = (\text{Number of distinct DP states}) \times (\text{Work per state transition})$$
- Fibonacci: $(n+1)$ states $\times O(1)$ transition $= O(n)$.
- 2D DP (e.g., LCS of lengths $m, n$): $O(mn)$ states $\times O(1)$ transition $= O(mn)$.

#### Memoization vs. Tabulation (Edge Cases & Trade-offs)
- **Memoization (Top-Down):** Computes only states actually reachable from the initial call; incurs recursion stack space $O(\text{recursion depth})$.
- **Tabulation (Bottom-Up):** Fills the entire state table systematically; no recursion overhead and allows **space optimization** (e.g., keeping only 1 or 2 previous rows).

#### Connections to Other GATE Subjects
- **Graph Algorithms:** Floyd-Warshall ($O(V^3)$ all-pairs shortest path) and Bellman-Ford ($O(VE)$ single-source shortest path with negative edges) are direct applications of DP.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2015, Set 2 (MCQ, 2 Marks)
**Concept Tested:** Distinguishing algorithmic paradigms (Dynamic Programming vs. Greedy vs. Divide and Conquer vs. Graph Search).

**Question:**
Match the algorithms with their design paradigms:

| List I (Algorithms) | List II (Design Paradigms) |
| :--- | :--- |
| 1. Dijkstra's Shortest Path | i. Divide and Conquer |
| 2. Floyd-Warshall algorithm (all-pairs shortest path) | ii. Dynamic Programming |
| 3. Binary search on a sorted array | iii. Greedy design |
| 4. Backtracking search on a graph | iv. Depth-first search |
| | v. Breadth-first search |

**Step-by-Step Solution:**
1. **Dijkstra's Shortest Path $\rightarrow$ iii (Greedy design):** At every step, Dijkstra greedily picks the unvisited vertex with the smallest tentative distance and finalizes it.
2. **Floyd-Warshall algorithm $\rightarrow$ ii (Dynamic Programming):** It defines `dist[k][i][j]` (shortest path from $i$ to $j$ using intermediate vertices from $\{1, \dots, k\}$) via the recurrence:
   $$\text{dist}[k][i][j] = \min\big(\text{dist}[k-1][i][j],\; \text{dist}[k-1][i][k] + \text{dist}[k-1][k][j]\big)$$
   This directly uses optimal substructure and overlapping subproblems.
3. **Binary search on a sorted array $\rightarrow$ i (Divide and Conquer):** It halves the search interval at each step into an independent subproblem of size $n/2$.
4. **Backtracking search on a graph $\rightarrow$ iv (Depth-first search):** Backtracking explores one branch completely and backtracks when stuck, which is DFS traversal.

**Answer:** `1 – iii, 2 – ii, 3 – i, 4 – iv`

---

### 5. Common Mistakes & Traps
1. **Trap: "Overlapping subproblems alone means DP works."**
   - Wrong! You *must* also have **Optimal Substructure** (e.g., Longest Simple Path has overlapping subproblems in naive recursion, yet lacks optimal substructure).
2. **Trap: "Optimal substructure alone means DP is needed."**
   - Wrong! Merge Sort has optimal substructure without overlapping subproblems (Divide & Conquer). Dijkstra/Activity Selection have optimal substructure plus the Greedy Choice Property (Greedy).
3. **Trap: Confusing Top-Down Memoization with Naive Recursion.**
   - Both look recursive in code, but naive recursion takes exponential time on overlapping subproblems, whereas memoization runs in polynomial time by caching each state.

---

### 6. Revision Notes (Subtopic 1)
- **DP = Optimal Substructure + Overlapping Subproblems.**
- **Two implementations:**
  - *Memoization (Top-Down):* Recursive + lookup cache.
  - *Tabulation (Bottom-Up):* Iterative table filling from base cases.
- **DP Time Formula:** $\text{Number of distinct states} \times \text{Time per state}$.
- **Key distinction:**
  - Divide & Conquer $\rightarrow$ independent subproblems.
  - Dynamic Programming $\rightarrow$ overlapping subproblems, checks all choices.
  - Greedy $\rightarrow$ commits to 1 locally best choice (Greedy Choice Property).
- **Must understand thoroughly before moving on:**
  - Why naive Fibonacci is $\Theta(\phi^n)$ / $O(2^n)$ and DP Fibonacci is $O(n)$.
  - Why Shortest Path has optimal substructure while Longest Simple Path does not.
  - Difference between Memoization and Tabulation.

---

## Subtopic 2: Longest Common Subsequence (LCS)

### 1. Subtopic Importance
- **GATE CSE Importance:** Very high. LCS is explicitly listed in the official GATE syllabus and tested via recurrence completion, 2D table filling, counting distinct LCSs, and time/space complexity questions.
- **Frequently Tested Concepts:**
  - Subsequence vs. Substring distinction.
  - Complete DP recurrence and base cases ($0$-indexed strings in a $(m+1)\times(n+1)$ table).
  - Backtracking the DP table to find the LCS or count distinct LCSs.
  - Complexity ($O(mn)$ time, $O(\min(m, n))$ space for length only).
- **Prerequisites:** 2D arrays, recursion, and DP Foundations (Optimal Substructure & Overlapping Subproblems from Subtopic 1).

---

### 2. Conceptual Teaching

#### Subsequence vs. Substring (Never Confuse These!)
- **Substring:** Characters must be **contiguous** (adjacent). E.g., `"BCD"` is a substring of `"ABCDE"`, while `"ACE"` is **not**.
- **Subsequence:** Characters are obtained by deleting $0$ or more characters while keeping the **relative left-to-right order**. Gaps are allowed! E.g., `"ACE"` **is** a subsequence of `"ABCDE"`.
  - A string of length $n$ has **$2^n$** subsequences.

#### Problem Statement
Given two strings $X$ of length $m$ and $Y$ of length $n$ (0-indexed: $X[0 \dots m-1]$, $Y[0 \dots n-1]$), find the length (and characters) of the **longest subsequence** present in both $X$ and $Y$.

#### Real-World Analogy
Think of `git diff` comparing two versions of a source file: the unchanged lines that appear in the same top-to-bottom order in both files form the Longest Common Subsequence of lines!

#### Step-by-Step Derivation of the DP Recurrence
Define the DP state:
$$L(i, j) = \text{length of the LCS of prefix } X[0 \dots i-1] \text{ and prefix } Y[0 \dots j-1]$$
for $0 \le i \le m$ and $0 \le j \le n$.

1. **Base Case ($i = 0$ or $j = 0$):**
   One of the prefixes is empty (`""`), so no common characters exist:
   $$L(i, 0) = 0 \quad \text{and} \quad L(0, j) = 0$$

2. **Case 1 — Last Characters Match ($X[i-1] = Y[j-1]$):**
   Suppose both prefixes end in the same character $c$.
   - Including $c$ at the end of the optimal LCS of $(X[0 \dots i-2], Y[0 \dots j-2])$ increases the length by $1$.
   - (Optimal substructure guarantees we never gain more by leaving out this matching tail character!)
   $$L(i, j) = 1 + L(i-1, j-1)$$

3. **Case 2 — Last Characters Do NOT Match ($X[i-1] \ne Y[j-1]$):**
   Since $X[i-1] \ne Y[j-1]$, they cannot both be the final character of a common subsequence. Thus at least one of them is unused, giving two subproblems:
   - Drop $X[i-1]$: $L(i-1, j)$
   - Drop $Y[j-1]$: $L(i, j-1)$
   $$L(i, j) = \max\big( L(i-1, j),\; L(i, j-1) \big)$$

#### Step-by-Step Numerical Trace
Let $X = \text{"ABCD"}$ ($m=4$) and $Y = \text{"AEBD"}$ ($n=4$). Fill the $5 \times 5$ table row by row:

| | $\varepsilon$ | `A` ($j=1$) | `E` ($j=2$) | `B` ($j=3$) | `D` ($j=4$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $\varepsilon$ | 0 | 0 | 0 | 0 | 0 |
| `A` ($i=1$) | 0 | **1** ($\nwarrow$) | 1 | 1 | 1 |
| `B` ($i=2$) | 0 | 1 | 1 | **2** ($\nwarrow$) | 2 |
| `C` ($i=3$) | 0 | 1 | 1 | 2 | 2 |
| `D` ($i=4$) | 0 | 1 | 1 | 2 | **3** ($\nwarrow$) |

- Cell `(1,1)` (`A==A`): $1 + L(0,0) = 1$.
- Cell `(2,3)` (`B==B`): $1 + L(1,2) = 1 + 1 = 2$.
- Cell `(4,4)` (`D==D`): $1 + L(3,3) = 1 + 2 = 3$.
- **Backtracking from `(4,4)`:** Collect diagonal matches ($\nwarrow$) $\rightarrow$ **`"ABD"`**, length = **3**.

---

### 3. GATE-Level Depth

#### Time & Space Complexity
- **Naive Recursion (no memoization):** Up to 2 recursive calls per mismatch $\implies \mathbf{O(2^{m+n})}$ exponential time.
- **DP Table (Memoization / Tabulation):**
  - Number of states $= (m+1)(n+1) = \Theta(mn)$, each taking $O(1)$ work.
  - **Time Complexity:** **$\Theta(mn)$**.
  - **Space Complexity:** **$\Theta(mn)$** to store the table (required for easy backtracking).
  - **Space-Optimized (Length Only):** Since row $i$ only reads row $i-1$, keeping 2 rolling arrays of size $\min(m, n)+1$ reduces space to **$O(\min(m, n))$**!

#### Classic GATE Reductions Based on LCS
1. **Longest Palindromic Subsequence (LPS):**
   $$\text{LPS}(S) = \text{LCS}\big(S,\; \text{reverse}(S)\big)$$
2. **Shortest Common Supersequence (SCS) Length:**
   $$\text{SCS}(X, Y) = m + n - \text{LCS}(X, Y)$$
3. **Minimum Insertions & Deletions to convert $X \to Y$:**
   - Deletions $= m - \text{LCS}(X, Y)$, Insertions $= n - \text{LCS}(X, Y)$, Total $= m + n - 2\cdot\text{LCS}(X, Y)$.
4. **Longest Common Substring (Contrast!):**
   - On mismatch ($X[i-1] \ne Y[j-1]$), set $L_{\text{substr}}(i, j) = \mathbf{0}$ (not $\max$), and take the maximum across *all* cells in the table!

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2009 (MCQ, 2 Marks)
**Concept Tested:** Exact recurrence relation of LCS with 0-indexed strings.

**Question:**
We are given two sequences $X[m]$ and $Y[n]$ of lengths $m$ and $n$ respectively, with indexes starting from $0$. We wish to find the length of the LCS as $l(m, n)$, where:
$$l(i, j) = \begin{cases} 0, & \text{if either } i = 0 \text{ or } j = 0 \\ \text{expr1}, & \text{if } i, j > 0 \text{ and } X[i-1] = Y[j-1] \\ \text{expr2}, & \text{if } i, j > 0 \text{ and } X[i-1] \neq Y[j-1] \end{cases}$$
Identify the correct `expr1` and `expr2`.

**Step-by-Step Solution:**
1. When $X[i-1] = Y[j-1]$ (match), we include this common character and add $1$ to the LCS of prefixes ending at $i-1$ and $j-1$:
   $$\text{expr1} \equiv l(i-1, j-1) + 1$$
2. When $X[i-1] \neq Y[j-1]$ (mismatch), we skip either $X[i-1]$ or $Y[j-1]$ and take the larger result:
   $$\text{expr2} \equiv \max\big(l(i-1, j),\; l(i, j-1)\big)$$

---

#### PYQ 2 — GATE CSE 2014, Set 2 (NAT, 2 Marks)
**Concept Tested:** Computing LCS length and counting distinct LCS strings.

**Question:**
Consider two strings $A = \text{"qpqrr"}$ and $B = \text{"pqprqrp"}$. Let $x$ be the length of the longest common subsequence (not necessarily contiguous) between $A$ and $B$ and let $y$ be the number of such longest common subsequences between $A$ and $B$. Then $x + 10y =$ ______.

**Step-by-Step Solution:**
1. **Build the $6 \times 8$ DP table ($m=5, n=7$):**

   | | `-` | `p` | `q` | `p` | `r` | `q` | `r` | `p` |
   | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
   | `-` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
   | `q` | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 |
   | `p` | 0 | 1 | 1 | 2 | 2 | 2 | 2 | 2 |
   | `q` | 0 | 1 | 2 | 2 | 2 | 3 | 3 | 3 |
   | `r` | 0 | 1 | 2 | 2 | 3 | 3 | 4 | 4 |
   | `r` | 0 | 1 | 2 | 2 | 3 | 3 | 4 | **4** |

   So the LCS length is **$x = 4$**.

2. **Count all *distinct* common subsequences of length $4$:**
   Since $A = \text{"qpqrr"}$ has length $5$, any length-$4$ subsequence of $A$ is formed by dropping **1 character** from $A$:
   - Drop 1st char (`q`) $\rightarrow$ `"pqrr"`: Is it in `B = "pqprqrp"`? (`p q _ r _ r _`) $\rightarrow$ **YES**!
   - Drop 2nd char (`p`) $\rightarrow$ `"qqrr"`: `B` only has one `r` after the second `q` $\rightarrow$ **NO**.
   - Drop 3rd char (`q`) $\rightarrow$ `"qprr"`: Is it in `B = "pqprqrp"`? (`_ q p r _ r _`) $\rightarrow$ **YES**!
   - Drop 4th or 5th char (`r`) $\rightarrow$ `"qpqr"`: Is it in `B = "pqprqrp"`? (`_ q p _ q r _`) $\rightarrow$ **YES**!

   Distinct LCS strings $= \{\text{"pqrr"},\; \text{"qprr"},\; \text{"qpqr"}\} \implies \mathbf{y = 3}$.

3. **Compute $x + 10y$:**
   $$x + 10y = 4 + 10(3) = \mathbf{34}$$

**Answer:** **34**

---

### 5. Common Mistakes & Traps
1. **Trap: Counting DP backtracking *paths* instead of *distinct* LCS strings.**
   - In `A = "qpqrr"`, dropping the 4th `r` or the 5th `r` both yield `"qpqr"`. Always count **unique strings** (a set!), not paths!
2. **Trap: Confusing LCS (subsequence) with Longest Common Substring.**
   - Substring sets mismatch cell to `0`; subsequence sets it to $\max(L(i-1,j), L(i,j-1))$.
3. **Trap: Off-by-one character indexing ($X[i]$ vs $X[i-1]$).**
   - When DP indices $i, j$ run from $0$ to $m, n$ (with $0$ meaning empty prefix), 0-indexed strings are accessed at **$X[i-1]$** and **$Y[j-1]$**.

---

### 6. Revision Notes (Subtopic 2 — LCS)
- **Recurrence:**
  - $L(i, 0) = L(0, j) = 0$
  - Match ($X[i-1] = Y[j-1]$): $1 + L(i-1, j-1)$
  - Mismatch ($X[i-1] \ne Y[j-1]$): $\max(L(i-1, j),\; L(i, j-1))$
- **Complexity:** **$\Theta(mn)$** time; **$\Theta(mn)$** space (or **$O(\min(m,n))$** for length only).
- **Useful formulas:** $\text{LPS}(S) = \text{LCS}(S, S^R)$; $\text{SCS} = m + n - \text{LCS}$.
- **Must understand thoroughly before moving on:**
  - Why match adds $1$ to $L(i-1, j-1)$ and mismatch takes $\max(L(i-1,j), L(i,j-1))$.
  - How to fill and backtrack the 2D table without off-by-one errors.
  - How to count *distinct* LCSs (avoiding duplicate strings).

---

## Subtopic 3: Matrix Chain Multiplication (MCM)

### 1. Subtopic Importance
- **GATE CSE Importance:** Very high. MCM is explicitly listed in the official GATE syllabus and is tested frequently via numerical scalar-multiplication cost calculations (e.g., GATE 2011, 2016) and optimal parenthesization structure (e.g., GATE 2018).
- **Frequently Tested Concepts:**
  - Setting up the dimension array $p_0, p_1, \dots, p_n$ ($n+1$ dimensions for $n$ matrices).
  - The interval-DP recurrence $m[i, j]$ and diagonal filling order (by chain length $L = 2 \dots n$).
  - Time complexity $\Theta(n^3)$, space complexity $\Theta(n^2)$, and Catalan number $C_{n-1}$ of parenthesizations.
- **Prerequisites:** Matrix multiplication rules, 2D arrays, and DP Foundations (Subtopic 1).

---

### 2. Conceptual Teaching

#### Why Does Parenthesization Matter?
Multiplying a matrix of size $p \times q$ by a matrix of size $q \times r$ produces a matrix of size $p \times r$ and takes **$p \cdot q \cdot r$ scalar multiplications** (standard algorithm).
Because matrix multiplication is **associative**, $(AB)C = A(BC)$ produces the exact same output matrix—**but** the work done can vary wildly!

**Example:** Let $A$ be $10 \times 100$, $B$ be $100 \times 5$, and $C$ be $5 \times 50$:
- **$(AB)C$:**
  - $AB$ ($10 \times 100$ by $100 \times 5$): $10 \cdot 100 \cdot 5 = 5{,}000$ multiplications (result $10 \times 5$).
  - $(AB)C$ ($10 \times 5$ by $5 \times 50$): $10 \cdot 5 \cdot 50 = 2{,}500$ multiplications.
  - **Total = $7{,}500$** scalar multiplications.
- **$A(BC)$:**
  - $BC$ ($100 \times 5$ by $5 \times 50$): $100 \cdot 5 \cdot 50 = 25{,}000$ multiplications (result $100 \times 50$).
  - $A(BC)$ ($10 \times 100$ by $100 \times 50$): $10 \cdot 100 \cdot 50 = 50{,}000$ multiplications.
  - **Total = $75{,}000$** ($10\times$ slower!).

#### Dimension Array Convention ($p_0, p_1, \dots, p_n$)
For a chain of $n$ compatible matrices $A_1, A_2, \dots, A_n$:
- $A_i$ has dimensions **$p_{i-1} \times p_i$** (so $n$ matrices are compactly described by $n + 1$ integers $p_0, p_1, \dots, p_n$).
- Any contiguous product $A_i A_{i+1} \cdots A_k$ has resulting dimensions **$p_{i-1} \times p_k$**.

#### Step-by-Step Derivation of the Interval DP Recurrence
Define the DP state for $1 \le i \le j \le n$:
$$m[i, j] = \text{minimum number of scalar multiplications to compute } A_i A_{i+1} \cdots A_j$$

1. **Base Case ($i = j$, chain of length $1$):**
   A single matrix requires no multiplication:
   $$m[i, i] = 0$$

2. **Recursive Case ($i < j$, chain of length $L = j - i + 1 \ge 2$):**
   Any parenthesization of $A_i \cdots A_j$ must perform one **final** multiplication between two sub-products at some split point $k$ ($i \le k < j$):
   $$\big(A_i \cdots A_k\big) \times \big(A_{k+1} \cdots A_j\big)$$
   - Cost of computing left sub-product $A_i \cdots A_k$ optimally: $m[i, k]$ (size $p_{i-1} \times p_k$).
   - Cost of computing right sub-product $A_{k+1} \cdots A_j$ optimally: $m[k+1, j]$ (size $p_k \times p_j$).
   - Cost of multiplying the two sub-products together: $p_{i-1} \cdot p_k \cdot p_j$.
   - Try all split points $k \in \{i, i+1, \dots, j-1\}$ and take the minimum:
     $$m[i, j] = \min_{i \le k < j} \Big( m[i, k] + m[k+1, j] + p_{i-1} \cdot p_k \cdot p_j \Big)$$

3. **Evaluation Order (Diagonal / By Chain Length):**
   Because $m[i, j]$ depends on strictly shorter chains $m[i, k]$ and $m[k+1, j]$, we compute:
   - Chain length $L = 1$ (main diagonal: all $0$s),
   - Then $L = 2$ ($m[1,2], m[2,3], \dots$),
   - Then $L = 3$ ($m[1,3], m[2,4], \dots$),
   - Up to $L = n$ ($m[1, n]$).

---

### 3. GATE-Level Depth

#### Counting Parenthesizations (Catalan Number)
The number of ways to fully parenthesize $n$ matrices equals the $(n-1)$-th **Catalan number**:
$$P(n) = C_{n-1} = \frac{1}{n}\binom{2n - 2}{n - 1} = \Omega\!\left(\frac{4^n}{n^{3/2}}\right)$$
- $n=1 \to 1$, $n=2 \to 1$, $n=3 \to 2$, $n=4 \to 5$, $n=5 \to 14$.
- Brute force is exponential, whereas DP solves it in polynomial time!

#### Time & Space Complexity
- **Distinct DP states $(i, j)$ with $1 \le i \le j \le n$:** $\frac{n(n+1)}{2} = \Theta(n^2)$.
- **Choices of split $k$ per state:** At most $n - 1 = O(n)$.
- **Total Time Complexity:** **$\Theta(n^3)$** (3 nested loops: chain length $L$, start index $i$, split index $k$).
- **Space Complexity:** **$\Theta(n^2)$** (for the $m[i, j]$ cost table and $s[i, j]$ optimal split table).

#### Cross-Subject Link in GATE
- **Discrete Mathematics:** Catalan numbers $C_{n-1}$ also count full binary trees with $n$ leaves and valid balanced parentheses strings of length $2(n-1)$.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2016, Set 2 (NAT, 2 Marks)
**Concept Tested:** Computing minimum scalar multiplications via the MCM DP table.

**Question:**
Let $A_1, A_2, A_3,$ and $A_4$ be four matrices of dimensions $10 \times 5$, $5 \times 20$, $20 \times 10$, and $10 \times 5$, respectively. The minimum number of scalar multiplications required to find the product $A_1 A_2 A_3 A_4$ using the basic matrix multiplication method is ______.

**Step-by-Step Solution:**
Dimension array: $p = [10, 5, 20, 10, 5]$ ($p_0=10, p_1=5, p_2=20, p_3=10, p_4=5$).

1. **Length $L = 1$:** $m[1,1] = m[2,2] = m[3,3] = m[4,4] = 0$.
2. **Length $L = 2$:**
   - $m[1,2] = p_0 p_1 p_2 = 10 \times 5 \times 20 = 1000$
   - $m[2,3] = p_1 p_2 p_3 = 5 \times 20 \times 10 = 1000$
   - $m[3,4] = p_2 p_3 p_4 = 20 \times 10 \times 5 = 1000$
3. **Length $L = 3$:**
   - $m[1,3] = \min\begin{cases} k=1: & 0 + 1000 + 10\cdot 5\cdot 10 = 1500 \\ k=2: & 1000 + 0 + 10\cdot 20\cdot 10 = 3000 \end{cases} = \mathbf{1500}$ ($k=1$)
   - $m[2,4] = \min\begin{cases} k=2: & 0 + 1000 + 5\cdot 20\cdot 5 = 1500 \\ k=3: & 1000 + 0 + 5\cdot 10\cdot 5 = \mathbf{1250} \end{cases} = \mathbf{1250}$ ($k=3$)
4. **Length $L = 4$ ($m[1,4]$):**
   - $k=1$: $m[1,1] + m[2,4] + p_0 p_1 p_4 = 0 + 1250 + 10\cdot 5\cdot 5 = 1250 + 250 = \mathbf{1500}$
   - $k=2$: $m[1,2] + m[3,4] + p_0 p_2 p_4 = 1000 + 1000 + 10\cdot 20\cdot 5 = 3000$
   - $k=3$: $m[1,3] + m[4,4] + p_0 p_3 p_4 = 1500 + 0 + 10\cdot 10\cdot 5 = 2000$
   - Minimum: $m[1,4] = \mathbf{1500}$ (achieved by $(A_1((A_2 A_3)A_4))$).

**Answer:** **1500**

---

#### PYQ 2 — GATE CSE 2018 (MCQ, 2 Marks)
**Concept Tested:** Reconstructing the optimal parenthesization from the split table $s[i, j]$.

**Question:**
Define $G_i G_{i+1}$ as an explicitly computed pair for a given parenthesization if they are directly multiplied. Consider a matrix chain $F_1 F_2 F_3 F_4 F_5$ with dimensions:
$F_1: 2 \times 25,\; F_2: 25 \times 3,\; F_3: 3 \times 16,\; F_4: 16 \times 1,\; F_5: 1 \times 1000$.
In the parenthesization minimizing total scalar multiplications, the explicitly computed pair(s) is/are:
(A) $F_1 F_2$ and $F_3 F_4$ only
(B) $F_2 F_3$ only
(C) $F_3 F_4$ only
(D) $F_1 F_2$ and $F_4 F_5$ only

**Step-by-Step Solution:**
Dimension array: $p = [2, 25, 3, 16, 1, 1000]$.
1. **$L = 2$:**
   - $m[1,2] = 2\cdot 25\cdot 3 = 150$
   - $m[2,3] = 25\cdot 3\cdot 16 = 1200$
   - $m[3,4] = 3\cdot 16\cdot 1 = 48$
   - $m[4,5] = 16\cdot 1\cdot 1000 = 16000$
2. **$L = 3$:**
   - $m[1,3] = \min(0+1200+2\cdot 25\cdot 16 = 2000,\;\; 150+0+2\cdot 3\cdot 16 = \mathbf{246}) = 246$ ($s=2$)
   - $m[2,4] = \min(0+48+25\cdot 3\cdot 1 = \mathbf{123},\;\; 1200+0+25\cdot 16\cdot 1 = 1600) = 123$ ($s=2$)
   - $m[3,5] = \min(0+16000+3\cdot 16\cdot 1000 = 64000,\;\; 48+0+3\cdot 1\cdot 1000 = \mathbf{3048}) = 3048$ ($s=4$)
3. **$L = 4$:**
   - $m[1,4] = \min\begin{cases} k=1: & 0 + 123 + 2\cdot 25\cdot 1 = \mathbf{173} \\ k=2: & 150 + 48 + 2\cdot 3\cdot 1 = 204 \\ k=3: & 246 + 0 + 2\cdot 16\cdot 1 = 278 \end{cases} = 173$ ($s[1,4] = 1$)
   - $m[2,5] = \min\begin{cases} k=2: & 0 + 3048 + 25\cdot 3\cdot 1000 = 78048 \\ k=3: & 1200 + 16000 + 25\cdot 16\cdot 1000 = 417200 \\ k=4: & 123 + 0 + 25\cdot 1\cdot 1000 = \mathbf{25123} \end{cases} = 25123$ ($s[2,5] = 4$)
4. **$L = 5$ ($m[1,5]$):**
   - $k=1$: $0 + 25123 + 2\cdot 25\cdot 1000 = 75123$
   - $k=2$: $150 + 3048 + 2\cdot 3\cdot 1000 = 9198$
   - $k=3$: $246 + 16000 + 2\cdot 16\cdot 1000 = 48246$
   - $k=4$: $173 + 0 + 2\cdot 1\cdot 1000 = \mathbf{2173}$ ($s[1,5] = 4$)
5. **Trace optimal parenthesization:**
   - $s[1,5] = 4 \implies (F_1 F_2 F_3 F_4) F_5$
   - $s[1,4] = 1 \implies (F_1 (F_2 F_3 F_4)) F_5$
   - $s[2,4] = 2 \implies (F_1 (F_2 (F_3 F_4))) F_5$
   - The only adjacent pair multiplied directly is **$F_3 F_4$**.

**Answer:** **(C) $F_3 F_4$ only**

---

### 5. Common Mistakes & Traps
1. **Trap: Off-by-one error in the $p$-array ($p_{i} p_k p_j$ instead of $p_{i-1} p_k p_j$).**
   - Always check: $A_i$ has dimension $p_{i-1} \times p_i$, so $(A_i \cdots A_k)$ has rows $p_{i-1}$ and cols $p_k$.
2. **Trap: Checking only left-to-right or balanced parenthesization (`(A1 A2)(A3 A4)`).**
   - Always test all $k \in [i, j-1]$ systematically by chain length!
3. **Trap: Using a greedy heuristic ("multiply the cheapest adjacent pair first").**
   - Always compute the DP table—greedy is not guaranteed optimal for MCM.

---

### 6. Revision Notes (Subtopic 3 — Matrix Chain Multiplication)
- **Dimensions:** $A_i$ is $p_{i-1} \times p_i$ ($n+1$ numbers for $n$ matrices).
- **Recurrence:** $m[i, i] = 0$; for $i < j$:
  $$m[i, j] = \min_{i \le k < j} \big(m[i, k] + m[k+1, j] + p_{i-1} p_k p_j\big)$$
- **Evaluation order:** Increasing chain length $L = 2, 3, \dots, n$.
- **Complexity:** **$\Theta(n^3)$** time, **$\Theta(n^2)$** space.
- **Total parenthesizations:** $C_{n-1} = \frac{1}{n}\binom{2n-2}{n-1}$.
- **Must understand thoroughly before moving on:**
  - Why $p_{i-1} p_k p_j$ is the cost of the final merge step.
  - How to build the $m[i, j]$ table diagonally and backtrack splits $s[i, j]$.
  - Why MCM takes $\Theta(n^3)$ time and $\Theta(n^2)$ space.

---

## Subtopic 4: 0/1 Knapsack & Subset Sum

### 1. Subtopic Importance
- **GATE CSE Importance:** Very high. Both 0/1 Knapsack and Subset Sum are core DP topics in the official syllabus. Questions test writing the exact recurrence (distinguishing 0/1 vs. unbounded), tracing small DP tables, space optimization, and recognizing **pseudo-polynomial** time complexity ($O(nW)$).
- **Frequently Tested Concepts:**
  - Why `i - 1` (not `i`) is used in $K[i-1, w - w_i]$ and $X[i-1, j - a_i]$.
  - 0/1 Knapsack vs. Fractional Knapsack vs. Unbounded Knapsack.
  - Why $O(nW)$ is pseudo-polynomial (exponential in input bit-length).
- **Prerequisites:** 2D arrays, Greedy vs. DP (Fractional vs. 0/1 Knapsack), and DP Foundations (Subtopic 1).

---

### 2. Conceptual Teaching

#### Problem Statement (0/1 Knapsack)
You are given $n$ **indivisible** items and a knapsack of integer weight capacity $W$:
- Item $i$ has weight $w_i \in \mathbb{Z}^+$ and value $v_i > 0$.
- For each item $i$, you either **leave it** ($x_i = 0$) or **take it whole** ($x_i = 1$).
- **Goal:** Maximize $\sum_{i=1}^{n} v_i x_i$ subject to $\sum_{i=1}^{n} w_i x_i \le W$.

#### Real-World Analogy
You are packing sealed, unbreakable electronics (laptop, camera, monitor) into a carry-on bag with a strict $15\text{ kg}$ weight limit. You cannot pack half a laptop—each item is either completely in ($1$) or completely out ($0$).

#### Step-by-Step Derivation of the DP Recurrence
Define the DP state for $0 \le i \le n$ and $0 \le w \le W$:
$$K[i, w] = \text{maximum value achievable using a subset of items } \{1, 2, \dots, i\} \text{ with total weight } \le w$$

1. **Base Cases:**
   - $K[0, w] = 0$ for all $w$ ($0$ items $\implies$ $0$ value).
   - $K[i, 0] = 0$ for all $i$ ($0$ capacity $\implies$ $0$ value).

2. **Decision on Item $i$ at capacity $w$:**
   - **Case 1 ($w_i > w$): Item $i$ is too heavy to fit.** We have no choice but to exclude item $i$:
     $$K[i, w] = K[i-1, w]$$
   - **Case 2 ($w_i \le w$): Item $i$ fits.** Compare the two choices and pick the maximum:
     - *Exclude item $i$:* Best value from $\{1, \dots, i-1\}$ within capacity $w$ is $K[i-1, w]$.
     - *Include item $i$:* Gain $v_i$, leaving $w - w_i$ capacity for items $\{1, \dots, i-1\}$, giving $v_i + K[i-1, w - w_i]$.
     $$K[i, w] = \max\big( K[i-1, w], \;\; v_i + K[i-1, w - w_i] \big)$$

#### Step-by-Step Numerical Trace
Consider $4$ items with capacity $W = 7$:
- Item 1: $(w_1=1, v_1=1)$
- Item 2: $(w_2=3, v_2=4)$
- Item 3: $(w_3=4, v_3=5)$
- Item 4: $(w_4=5, v_4=7)$

| Item / Cap $w$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0 (none)** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **1 ($w=1, v=1$)** | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| **2 ($w=3, v=4$)** | 0 | 1 | 1 | 4 | 5 | 5 | 5 | 5 |
| **3 ($w=4, v=5$)** | 0 | 1 | 1 | 4 | 5 | 6 | 6 | **9** |
| **4 ($w=5, v=7$)** | 0 | 1 | 1 | 4 | 5 | 7 | 8 | **9** |

- Check cell `(3, 7)` (Item 3: $w=4, v=5$): $\max(K[2, 7],\; 5 + K[2, 7-4]) = \max(5,\; 5 + 4) = \mathbf{9}$.
- Check cell `(4, 7)` (Item 4: $w=5, v=7$): $\max(K[3, 7],\; 7 + K[3, 7-5]) = \max(9,\; 7 + 1) = \mathbf{9}$.
- **Backtrack from `(4, 7)`:**
  - $K[4, 7] = 9 = K[3, 7]$ $\rightarrow$ Item 4 not picked.
  - $K[3, 7] = 9 \neq K[2, 7] = 5$ $\rightarrow$ **Pick Item 3** ($w=4, v=5$), move to $w = 7 - 4 = 3$.
  - $K[2, 3] = 4 \neq K[1, 3] = 1$ $\rightarrow$ **Pick Item 2** ($w=3, v=4$), move to $w = 3 - 3 = 0$.
- **Optimal Subset:** $\{\text{Item 2}, \text{Item 3}\}$, Total Weight $= 3 + 4 = 7$, Max Value $= \mathbf{9}$.

#### Subset Sum Problem (Boolean Cousin of 0/1 Knapsack)
Given positive integers $S = \{a_1, a_2, \dots, a_n\}$ and target $W$, decide if a subset sums to **exactly $W$**.
Define $X[i, j] \in \{\text{TRUE}, \text{FALSE}\}$: whether a subset of $\{a_1, \dots, a_i\}$ sums to $j$:
- $X[i, 0] = \text{TRUE}$ (empty subset sums to $0$).
- For $i \ge 2$:
  - If $j < a_i$: $X[i, j] = X[i-1, j]$
  - If $j \ge a_i$: $X[i, j] = X[i-1, j] \;\lor\; X[i-1, j - a_i]$

---

### 3. GATE-Level Depth

#### Time & Space Complexity (Pseudo-Polynomial Analysis!)
- **Time Complexity:** $(n+1)(W+1)$ states $\times$ $O(1)$ transition $= \mathbf{\Theta(nW)}$.
- **Why $\Theta(nW)$ is Pseudo-Polynomial (Not Truly Polynomial!):**
  - If capacity $W$ is encoded in binary, it takes only $b = \lceil \log_2(W+1) \rceil$ bits.
  - Thus $W = \Theta(2^b)$ is **exponential** in the input size $b$!
  - $\Theta(nW)$ is polynomial in the *numeric magnitude* of $W$, so 0/1 Knapsack and Subset Sum are **NP-complete** (decision versions) and solved in **pseudo-polynomial** time by DP.
- **Space Complexity & 1D Optimization:**
  - Full table: $\Theta(nW)$ space (needed for simple backtracking).
  - Value only: **$O(W)$ space** using a 1D array `dp[0..W]`, iterating `w` **backward** from $W$ down to $w_i$:
    ```c
    for (i = 1; i <= n; i++)
        for (w = W; w >= w_i; w--)
            dp[w] = max(dp[w], v_i + dp[w - w_i]);
    ```
  - *Why backward?* Going from $W$ down to $w_i$ ensures `dp[w - w_i]` still holds the previous row's value (item $i$ used **at most once**).
  - *Contrast (Unbounded Knapsack):* Changing the inner loop to **forward** (`w = w_i` up to `W`) corresponds to $K[i, w] = \max(K[i-1, w],\; v_i + K[i, w - w_i])$, allowing unlimited copies of item $i$!

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2008 (Linked MCQs, 4 Marks)
**Concept Tested:** Subset-Sum 2D DP recurrence (`i - 1` vs `i`) and final answer cell.

**Question:**
The subset-sum problem is defined as follows: Given a set of $n$ positive integers $S = \{a_1, a_2, \dots, a_n\}$ and a positive integer $W$, is there a subset of $S$ whose elements sum to $W$? A dynamic program uses a 2D Boolean array $X$ with $n$ rows and $W + 1$ columns, where $X[i, j]$ ($1 \le i \le n$, $0 \le j \le W$) is TRUE iff there is a subset of $\{a_1, \dots, a_i\}$ whose elements sum to $j$.

- **Part 1:** Which recurrence is valid for $2 \le i \le n$ and $a_i \le j \le W$?
  (A) $X[i, j] = X[i-1, j] \lor X[i, j - a_i]$
  (B) $X[i, j] = X[i-1, j] \lor X[i-1, j - a_i]$
  *(plus distractors with $\land$ or wrong indices)*
- **Part 2:** Which entry of $X$ gives the final answer?

**Step-by-Step Solution:**
1. **Part 1:** To form sum $j$ using $\{a_1, \dots, a_i\}$, either:
   - Do **not** include $a_i$: possible iff $X[i-1, j]$ is TRUE; **OR**
   - **Include** $a_i$ (once): possible iff $\{a_1, \dots, a_{i-1}\}$ can form $j - a_i$, i.e., $X[i-1, j - a_i]$ is TRUE.
   - Using $X[i, j - a_i]$ (row $i$) would wrongly allow reusing $a_i$ multiple times!
   - Correct recurrence: **$X[i, j] = X[i-1, j] \lor X[i-1, j - a_i]$** (**Option (B)**).
2. **Part 2:** We want a subset of *all* $n$ elements $\{a_1, \dots, a_n\}$ summing to $W$, which is stored at **$X[n, W]$**.

*(Also recall **GATE CSE 2018** from Greedy Subtopic 1: 0/1 Knapsack DP gave $V_{\text{opt}} = 60$ vs. Greedy ratio-sort $V_{\text{greedy}} = 44$, difference $16$.)*

---

### 5. Common Mistakes & Traps
1. **Trap: Writing $K[i, w - w_i]$ instead of $K[i-1, w - w_i]$.**
   - Row $i$ allows reusing the same item (Unbounded Knapsack); 0/1 Knapsack must read from row **$i - 1$**.
2. **Trap: Iterating `w` forward in 1D space-optimized 0/1 Knapsack.**
   - Forward iteration overwrites smaller indices early and accidentally solves Unbounded Knapsack. Always iterate **backward** ($W$ down to $w_i$) for 0/1!
3. **Trap: Claiming 0/1 Knapsack runs in polynomial time because $O(nW)$ looks quadratic.**
   - $O(nW)$ is **pseudo-polynomial** (exponential in $\log W$, the bit-length of $W$).

---

### 6. Revision Notes (Subtopic 4 & Complete Dynamic Programming Cheat Sheet)
- **0/1 Knapsack:** $K[i, w] = \max(K[i-1, w],\; v_i + K[i-1, w - w_i])$ for $w_i \le w$.
- **Subset Sum:** $X[i, j] = X[i-1, j] \lor X[i-1, j - a_i]$ for $a_i \le j$.
- **Complexity:** **$O(nW)$** pseudo-polynomial time; $O(nW)$ space ($O(W)$ with backward 1D loop).

#### Master Comparison Table (All Dynamic Programming Topics)
| Problem | DP State | Time Complexity | Space Complexity |
| :--- | :--- | :---: | :---: |
| **Fibonacci** | $F(i)$ | $O(n)$ | $O(n)$ or $O(1)$ |
| **LCS** | $L(i, j)$ for prefixes $i, j$ | $\Theta(mn)$ | $\Theta(mn)$ or $O(\min(m,n))$ |
| **Matrix Chain Multiplication** | $m[i, j]$ for chain $A_i \cdots A_j$ | $\Theta(n^3)$ | $\Theta(n^2)$ |
| **0/1 Knapsack / Subset Sum** | $K[i, w]$ / $X[i, j]$ | $\Theta(nW)$ *(pseudo-poly)* | $\Theta(nW)$ or $O(W)$ |
| **Bellman-Ford (Graph DP)** | $\text{dist}_k[v]$ ($\le k$ edges) | $O(VE)$ | $O(V)$ |
| **Floyd-Warshall (Graph DP)** | $D^{(k)}[i][j]$ (via $\{1..k\}$) | $O(V^3)$ | $O(V^2)$ |

- **Must understand thoroughly:**
  - Why row `i - 1` (and backward 1D loop) enforces the 0/1 constraint.
  - Why $O(nW)$ is pseudo-polynomial, not polynomial.
  - How to trace and backtrack the 2D Knapsack table.
