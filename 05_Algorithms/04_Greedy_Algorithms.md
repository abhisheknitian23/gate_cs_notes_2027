# Greedy Algorithms

**Subject:** Algorithms  
**Official GATE CSE Syllabus Scope:** Greedy choice property, Huffman coding, fractional knapsack, job sequencing, and activity selection.

---

## 1. Topic Importance (Overall Topic Overview)
- **GATE CSE Weightage & Role:** Greedy algorithms are a core part of **Algorithms** (typically 1–2 questions directly or via greedy graph algorithms like MST/Dijkstra, worth 2–4 marks). Even when not asked directly, greedy thinking shows up in OS scheduling and Data Structures.
- **High-Priority Subtopics (in order of GATE frequency):**
  1. **Huffman Coding** (very frequently tested — optimal prefix codes, expected code length, tree properties)
  2. **Greedy Foundations & Fractional vs 0/1 Knapsack** (why greedy works or fails, ratio sorting)
  3. **Job Sequencing with Deadlines** (profit maximization with unit-time jobs)
  4. **Activity Selection Problem** (interval scheduling, finish-time sorting)
  5. *(Connected in Graph Algorithms)* **Prim's, Kruskal's MST & Dijkstra's Shortest Path**
- **Frequently Tested Concepts:**
  - Identifying whether a problem satisfies the **Greedy Choice Property** or requires **Dynamic Programming**.
  - Computing optimal cost/profit/average length by tracing the greedy criterion step by step.
  - Time complexity of greedy algorithms (usually dominated by sorting or a min/max-heap: $O(n \log n)$).
- **Prerequisites:**
  - Asymptotic notation ($O$, $\Omega$, $\Theta$)
  - Sorting algorithms ($O(n \log n)$)
  - Basic tree & binary heap (priority queue) operations

### Subtopic Roadmap
1. **Subtopic 1:** Greedy Foundations (Greedy Choice Property, Optimal Substructure, When Greedy Works vs Fails) ← *Covered*
2. **Subtopic 2:** Activity Selection Problem ← *Covered*
3. **Subtopic 3:** Fractional Knapsack Problem ← *Covered*
4. **Subtopic 4:** Job Sequencing with Deadlines ← *Covered*
5. **Subtopic 5:** Huffman Coding ← *Covered below*

---

## Subtopic 1: Greedy Foundations (Greedy Choice Property, Optimal Substructure & When Greedy Fails)

### 2. Conceptual Teaching

#### What is a Greedy Algorithm?
A **greedy algorithm** solves an optimization problem (finding the maximum or minimum of something) by making a sequence of choices. At **each step**, it picks the choice that looks **best right now** (locally optimal), without worrying about future consequences and without ever undoing or backtracking on a previous decision.

#### Real-World Analogy: Giving Change at a Shop
Suppose a customer needs ₹18 in change and you have unlimited coins/notes of denominations $\{1, 2, 5, 10\}$.
- Step 1: Pick the largest denomination $\le 18 \rightarrow$ **₹10** (remaining: $18 - 10 = 8$).
- Step 2: Pick the largest denomination $\le 8 \rightarrow$ **₹5** (remaining: $8 - 5 = 3$).
- Step 3: Pick the largest denomination $\le 3 \rightarrow$ **₹2** (remaining: $3 - 2 = 1$).
- Step 4: Pick the largest denomination $\le 1 \rightarrow$ **₹1** (remaining: $1 - 1 = 0$).
Total coins = 4. Here, the locally best move ("grab the biggest coin that fits") happened to give the global minimum number of coins.

#### Why Does Greedy Work Sometimes and Fail Other Times?
Now change the coin system to $\{1, 3, 4\}$ and ask for **₹6** using minimum coins:
- **Greedy approach:**
  - Largest coin $\le 6$ is **4** $\rightarrow$ remaining $6 - 4 = 2$.
  - Largest coin $\le 2$ is **1** $\rightarrow$ remaining $2 - 1 = 1$.
  - Largest coin $\le 1$ is **1** $\rightarrow$ remaining $1 - 1 = 0$.
  - Greedy gives $4 + 1 + 1$ (**3 coins**).
- **Optimal approach:**
  - $3 + 3 = 6$ (**2 coins**).

Why did greedy fail here? Because picking `4` at Step 1 locked us out of the better combination `3 + 3`.

#### The Two Mathematical Properties Required for Greedy Correctness
For a greedy algorithm to **guarantee** a globally optimal solution, the problem must satisfy **both**:

1. **Greedy Choice Property:**
   - A globally optimal solution can be reached by making a **locally optimal (greedy) choice**.
   - More formally: at the first step, there exists at least one optimal solution that contains the greedy choice.
   - Crucial difference from Dynamic Programming: in DP, we evaluate *all* choices at the current step, solve their subproblems, and then pick the best. In Greedy, we commit to the greedy choice **first** (top-down, one branch only), and only *one* smaller subproblem remains.

2. **Optimal Substructure:**
   - An optimal solution to the whole problem contains within it **optimal solutions to its subproblems**.
   - Mathematically, if $S$ is an optimal solution to problem $P$, and after making greedy choice $c$ we are left with subproblem $P'$, then:
     $$\text{Optimal}(P) = \{c\} \cup \text{Optimal}(P')$$
   - If you remove $c$ from $S$, the remaining part $S \setminus \{c\}$ must be optimal for $P'$; otherwise, replacing $S \setminus \{c\}$ with a better solution for $P'$ would improve $S$, contradicting that $S$ was optimal.

---

### 3. GATE-Level Depth

#### Greedy vs. Dynamic Programming (GATE Comparison)
| Feature | Greedy | Dynamic Programming |
| :--- | :--- | :--- |
| Decision strategy | Makes one locally best choice at each step | Evaluates all choices and picks the best |
| Subproblems solved | Only 1 subproblem remains after each choice | Multiple overlapping subproblems |
| Backtracking / Re-evaluation | Never reconsiders past choices | Combines bottom-up / memoized subproblem results |
| Optimal Substructure needed? | Yes | Yes |
| Greedy Choice Property needed? | Yes | No |
| Typical Time Complexity | $O(n \log n)$ (sort/heap) + $O(n)$ scan | Often $O(n^2)$ or $O(nW)$ (pseudo-polynomial) |

#### How We Prove a Greedy Algorithm Works (Standard Proof Pattern)
In GATE/CLRS, greedy correctness is usually proved by the **Exchange Argument**:
1. Suppose $O$ is any optimal solution, and $G$ is the greedy solution.
2. Find the first place where $O$ and $G$ differ.
3. Show that you can **exchange** (replace) the choice in $O$ with the greedy choice from $G$ without making $O$ worse (cost does not increase / value does not decrease) and without violating constraints.
4. Repeating this transforms $O$ into $G$, proving $G$ is also optimal!

#### Edge Cases & Exceptions
- **Discreteness breaks greedy:** Allowing fractions (Fractional Knapsack) often preserves the greedy choice property; forbidding fractions (0/1 Knapsack) breaks it because unused capacity cannot always be filled optimally by the next greedy pick.
- **Unweighted vs. Weighted / Negative weights:** Greedy shortest path (Dijkstra) works for non-negative edge weights, but fails when negative edge weights exist (requires Bellman-Ford / DP).

#### Connections to Other GATE Subjects
- **Graph Algorithms:** Prim's MST, Kruskal's MST, and Dijkstra's Shortest Path are all greedy algorithms.
- **Operating Systems:** Shortest Job First (SJF) / Shortest Remaining Time First (SRTF) minimize average waiting time using a greedy choice (always pick the shortest burst).
- **Computer Networks:** Link-state routing runs Dijkstra's greedy shortest-path algorithm.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2018 (NAT, 2 Marks)
**Concept Tested:** Why a greedy ratio-based strategy fails on 0/1 Knapsack ($V_{\text{opt}}$ vs. $V_{\text{greedy}}$).

**Question:**
Consider the weights and values of items listed below. Note that there is only one unit of each item.

| Item Number | Weight (in Kgs) | Value (in Rupees) |
| :---: | :---: | :---: |
| 1 | 10 | 60 |
| 2 | 7 | 28 |
| 3 | 4 | 20 |
| 4 | 2 | 24 |

The task is to pick a subset of these items such that their total weight is no more than $11\text{ Kgs}$ and their total value is maximized. Moreover, no item may be split.
- The total value of items picked by an optimal algorithm is denoted by $V_{\text{opt}}$.
- A greedy algorithm sorts the items by their value-to-weight ratios in descending order and packs them greedily, starting from the first item in the ordered list. The total value of items picked by the greedy algorithm is denoted by $V_{\text{greedy}}$.

The value of $V_{\text{opt}} - V_{\text{greedy}}$ is ______.

**Step-by-Step Solution:**

1. **Compute value-to-weight ratio ($\frac{\text{Value}}{\text{Weight}}$) for each item:**
   - Item 1: $\frac{60}{10} = 6$
   - Item 2: $\frac{28}{7} = 4$
   - Item 3: $\frac{20}{4} = 5$
   - Item 4: $\frac{24}{2} = 12$

2. **Sort items in descending order of ratio:**
   $$\text{Item 4 } (12) \rightarrow \text{Item 1 } (6) \rightarrow \text{Item 3 } (5) \rightarrow \text{Item 2 } (4)$$

3. **Trace the greedy algorithm (Capacity $W = 11\text{ Kgs}$, no splitting allowed):**
   - Check Item 4 ($w=2, v=24$): $2 \le 11 \implies$ **Pick Item 4**. Remaining capacity $= 11 - 2 = 9$.
   - Check Item 1 ($w=10, v=60$): $10 > 9 \implies$ **Skip Item 1** (cannot split).
   - Check Item 3 ($w=4, v=20$): $4 \le 9 \implies$ **Pick Item 3**. Remaining capacity $= 9 - 4 = 5$.
   - Check Item 2 ($w=7, v=28$): $7 > 5 \implies$ **Skip Item 2**.
   - Therefore:
     $$V_{\text{greedy}} = 24 + 20 = 44$$

4. **Find the optimal value $V_{\text{opt}}$ (check all feasible subsets with total weight $\le 11$):**
   - $\{1\}$: weight $= 10$, value $= 60$
   - $\{2, 3\}$: weight $= 7 + 4 = 11$, value $= 28 + 20 = 48$
   - $\{2, 4\}$: weight $= 7 + 2 = 9$, value $= 28 + 24 = 52$
   - $\{3, 4\}$: weight $= 4 + 2 = 6$, value $= 20 + 24 = 44$
   - Singletons $\{2\}, \{3\}, \{4\}$ give values $28, 20, 24$.
   - Maximum feasible value:
     $$V_{\text{opt}} = 60 \quad (\text{picking Item 1 alone})$$

5. **Compute $V_{\text{opt}} - V_{\text{greedy}}$:**
   $$V_{\text{opt}} - V_{\text{greedy}} = 60 - 44 = \mathbf{16}$$

---

### 5. Common Mistakes & Traps
1. **Trap: Assuming "Optimal Substructure $\implies$ Greedy works."**
   - Wrong! Both DP and Greedy require Optimal Substructure. Greedy *additionally* requires the **Greedy Choice Property**. For example, 0/1 Knapsack has optimal substructure, yet greedy fails.
2. **Trap: Stopping the greedy scan when an item doesn't fit.**
   - In the GATE 2018 question above, when Item 1 ($w=10$) does not fit in the remaining $9\text{ Kgs}$, the greedy list scan **continues** to Item 3 ($w=4$), which *does* fit! Stopping early would give $24$ instead of $44$.
3. **Trap: Confusing Fractional Knapsack with 0/1 Knapsack.**
   - Look closely for phrases like *"no item may be split"* (0/1 $\rightarrow$ DP needed for optimal) vs. *"items can be broken into fractions"* (Fractional $\rightarrow$ Greedy is optimal).
4. **Trap: Thinking any "intuitive" sorting criterion is greedy-optimal.**
   - Picking the "lightest item first" or "highest value first" often fails even when a *different* greedy criterion (like ratio, or earliest finish time) succeeds.

---

### 6. Revision Notes (Subtopic 1)
- **Greedy definition:** Makes the locally optimal choice at every step without backtracking.
- **Necessary properties for Greedy optimality:**
  1. **Greedy Choice Property:** Locally optimal choice leads to a globally optimal solution.
  2. **Optimal Substructure:** Optimal solution of the problem contains optimal solutions of its subproblems.
- **Formula check:** $\text{Optimal}(P) = \{c_{\text{greedy}}\} \cup \text{Optimal}(P')$.
- **Key contrast:** Greedy $\approx$ one choice, one subproblem, $O(n \log n)$ typical; DP $\approx$ all choices, overlapping subproblems.
- **Must understand thoroughly before moving on:**
  - Why `{1, 3, 4}` coins for target `6` breaks greedy.
  - Difference between Greedy Choice Property and Optimal Substructure.
  - Why 0/1 Knapsack violates the Greedy Choice Property (GATE 2018).

---

## Subtopic 2: Activity Selection Problem (Interval Scheduling)

### 1. Subtopic Importance
- **GATE CSE Importance:** High conceptual importance. Activity Selection is the classic textbook proof of the **Greedy Choice Property** using an Exchange Argument, and its dual variation (**Interval Partitioning / Minimum Rooms**) has been directly asked in GATE.
- **Frequently Tested Concepts:**
  - Choosing the correct greedy criterion (**earliest finish time**) vs. criteria that fail (earliest start, shortest duration).
  - Compatibility check ($s_j \ge f_i$).
  - Interval Partitioning (minimum rooms/platforms $=$ maximum concurrent overlap).
  - Weighted Activity Selection (when greedy fails and DP is required).
- **Prerequisites:** Sorting ($O(n \log n)$), Greedy Choice Property, and Exchange Argument (Subtopic 1).

---

### 2. Conceptual Teaching

#### Problem Statement
You are given $n$ activities $A_1, A_2, \dots, A_n$, where activity $A_i$ needs a single shared resource during the half-open time interval $[s_i, f_i)$ ($s_i < f_i$).
- Two activities $i$ and $j$ are **compatible** (non-overlapping) if $s_j \ge f_i$ or $s_i \ge f_j$.
- **Goal:** Select the **maximum number** of mutually compatible activities.

#### Real-World Analogy
One seminar room is available for the day, and $n$ student clubs submit `[start, end)` time requests. You want to approve as many clubs as possible without any two overlapping.

#### Why Tempting Greedy Criteria Fail
1. **Earliest Start Time ($s_i$ smallest) — FAILS:**
   - Suppose $A_1 = [1, 100)$, while $A_2 = [2, 3)$, $A_3 = [3, 4)$, $A_4 = [4, 5)$.
   - Picking $A_1$ gives **1** activity; optimal is $\{A_2, A_3, A_4\}$ (**3** activities).
2. **Shortest Duration ($f_i - s_i$ smallest) — FAILS:**
   - Suppose $A_1 = [1, 5)$, $A_2 = [4, 6)$ (duration $2$), $A_3 = [5, 9)$.
   - Picking shortest $A_2$ blocks both $A_1$ and $A_3$, giving **1** activity instead of $\{A_1, A_3\}$ (**2** activities).

#### The Optimal Greedy Rule: Earliest Finish Time ($f_i$ smallest)
**Intuition:** Always pick the compatible activity that **finishes earliest**, leaving the maximum remaining time on the clock for future activities.

**Step-by-Step Proof (Exchange Argument):**
1. Sort all activities by finish time: $f_1 \le f_2 \le \dots \le f_n$. Activity $1$ has the earliest finish time.
2. Let $O = \{a_1, a_2, \dots, a_k\}$ be *any* optimal solution, ordered so $f_{a_1} \le f_{a_2} \le \dots \le f_{a_k}$.
3. Because activity $1$ has the smallest finish time of *all* activities, $f_1 \le f_{a_1}$.
4. Replace $a_1$ with $1$: $O' = (O \setminus \{a_1\}) \cup \{1\} = \{1, a_2, \dots, a_k\}$.
5. Is $O'$ valid (non-overlapping)? Yes! Since $a_1$ and $a_2$ did not overlap in $O$, $f_{a_1} \le s_{a_2}$. Combining with $f_1 \le f_{a_1}$ gives $f_1 \le s_{a_2}$, so $1$ does not overlap $a_2$ (or any later $a_j$).
6. Since $|O'| = |O| = k$, activity $1$ belongs to an optimal solution! Repeating this on the remaining compatible activities $\{i : s_i \ge f_1\}$ proves the greedy algorithm is optimal.

#### Step-by-Step Numerical Trace
Consider $8$ activities:
$A_1[1,4),\; A_2[3,5),\; A_3[0,6),\; A_4[5,7),\; A_5[3,8),\; A_6[5,9),\; A_7[6,10),\; A_8[8,11)$.
1. **Sort by finish time $f_i$:** Already sorted ($4, 5, 6, 7, 8, 9, 10, 11$).
2. **Pick first activity:** Select **$A_1 [1, 4)$** (`last_finish = 4`).
3. **Scan remaining activities:**
   - $A_2 [3, 5)$: $s_2 = 3 < 4 \implies$ overlaps, skip.
   - $A_3 [0, 6)$: $s_3 = 0 < 4 \implies$ overlaps, skip.
   - $A_4 [5, 7)$: $s_4 = 5 \ge 4 \implies$ **Select $A_4$** (`last_finish = 7`).
   - $A_5 [3, 8)$: $s_5 = 3 < 7 \implies$ skip.
   - $A_6 [5, 9)$: $s_6 = 5 < 7 \implies$ skip.
   - $A_7 [6, 10)$: $s_7 = 6 < 7 \implies$ skip.
   - $A_8 [8, 11)$: $s_8 = 8 \ge 7 \implies$ **Select $A_8$** (`last_finish = 11`).
4. **Result:** $\{A_1, A_4, A_8\}$ — maximum **3** mutually compatible activities.

---

### 3. GATE-Level Depth

#### Time & Space Complexity
- **Sorting** $n$ intervals by finish time: **$O(n \log n)$**.
- **Greedy linear scan:** **$O(n)$**.
- **Total Time:** **$O(n \log n)$** (or **$O(n)$** if input is already sorted by finish time).
- **Auxiliary Space:** **$O(1)$** (with in-place sort, excluding output list).

#### Important Variations & Edge Cases
1. **Half-Open $[s_i, f_i)$ vs. Closed $[s_i, f_i]$ Intervals:**
   - Half-open intervals allow $s_j = f_i$ (e.g., $[1, 4)$ and $[4, 7)$ are compatible).
   - Closed intervals (if endpoints are inclusive) require $s_j > f_i$.
2. **Interval Partitioning (Minimum Rooms / Minimum Platforms):**
   - *Goal:* Schedule **all** $n$ activities using the **minimum number of rooms**.
   - *Greedy method:* Sort activities by **start time** (or sweep chronologically through start/end events), maintaining rooms in a min-heap of finish times.
   - *Key Theorem:* Minimum rooms needed $=$ **Maximum number of activities running simultaneously at any instant**. Time: $O(n \log n)$.
3. **Weighted Activity Selection (Greedy FAILS!):**
   - If each activity has a profit/weight $w_i$ and the goal is to maximize $\sum w_i$, greedy by finish time, weight, or weight/duration **all fail**. It requires **Dynamic Programming** ($O(n \log n)$).

#### Connections to Other GATE Subjects
- **Discrete Mathematics (Graph Theory):** Activity Selection is finding a Maximum Independent Set in an *interval graph*; Interval Partitioning is finding the Chromatic Number of an *interval graph* (which equals its maximum clique size).

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2003, Q69 (MCQ, 2 Marks)
**Concept Tested:** Interval Partitioning (minimum rooms $=$ maximum concurrent overlap).

**Question:**
The following are the starting and ending times of activities $A, B, C, D, E, F, G$ and $H$ respectively in chronological order:
`as bs cs ae ds ce es fs be de gs ee fe hs ge he`
*(Here, $x_s$ denotes the starting time and $x_e$ denotes the ending time of activity $X$.)*
We need to schedule the activities in a set of rooms available to us. An activity can be scheduled in a room only if the room is reserved for the activity for its entire duration. What is the minimum number of rooms required?
(A) 3 $\quad$ (B) 4 $\quad$ (C) 5 $\quad$ (D) 6

**Step-by-Step Solution:**
Trace the number of simultaneously active rooms chronologically (`+1` on start $x_s$, `-1` on end $x_e$):

| Event | Active Activities | Rooms Needed |
| :---: | :--- | :---: |
| `as` | $\{A\}$ | 1 |
| `bs` | $\{A, B\}$ | 2 |
| `cs` | $\{A, B, C\}$ | 3 |
| `ae` | $\{B, C\}$ | 2 |
| `ds` | $\{B, C, D\}$ | 3 |
| `ce` | $\{B, D\}$ | 2 |
| `es` | $\{B, D, E\}$ | 3 |
| `fs` | $\{B, D, E, F\}$ | **4 (Peak)** |
| `be` | $\{D, E, F\}$ | 3 |
| `de` | $\{E, F\}$ | 2 |
| `gs` | $\{E, F, G\}$ | 3 |
| `ee` | $\{F, G\}$ | 2 |
| `fe` | $\{G\}$ | 1 |
| `hs` | $\{G, H\}$ | 2 |
| `ge` | $\{H\}$ | 1 |
| `he` | $\emptyset$ | 0 |

The maximum number of overlapping activities at any instant is **4**, so at least 4 rooms are necessary (and 4 rooms suffice greedily).

**Answer:** **(B) 4**

---

### 5. Common Mistakes & Traps
1. **Trap: Sorting by start time or shortest duration for Activity Selection.**
   - Only **earliest finish time** guarantees maximum compatible activities on 1 resource.
2. **Trap: Using finish-time greedy when activities have weights/profits.**
   - Weighted Activity Selection requires Dynamic Programming, not Greedy.
3. **Trap: Tie-breaking errors at equal timestamps in Interval Partitioning.**
   - If one activity ends at $t$ and another starts at $t$ on half-open intervals $[s, f)$, process the **end** event before the **start** event so the freed room can be reused immediately!

---

### 6. Revision Notes (Subtopic 2 — Activity Selection)
- **Single resource (max activities):** Sort by **earliest finish time** $f_i$, then greedily pick whenever $s_j \ge \text{last\_finish}$.
- **Complexity:** **$O(n \log n)$** (or $O(n)$ if already sorted by finish time).
- **Minimum rooms (all activities):** Equals **maximum overlap** at any point in time ($O(n \log n)$ via sweep-line or start-time sort + min-heap).
- **Weighted activities:** Greedy fails $\rightarrow$ use **DP**.
- **Must understand thoroughly before moving on:**
  - Counterexamples showing why earliest start time and shortest duration fail.
  - Exchange argument proof for earliest finish time.
  - Difference between Activity Selection (1 room, max count) and Interval Partitioning (all tasks, min rooms).

---

## Subtopic 3: Fractional Knapsack Problem

### 1. Subtopic Importance
- **GATE CSE Importance:** High. Fractional Knapsack is one of the primary topics in the official GATE syllabus and is frequently contrasted with **0/1 Knapsack** (Dynamic Programming) to test whether you recognize when the Greedy Choice Property holds vs. when it breaks.
- **Frequently Tested Concepts:**
  - Why sorting by **value-to-weight ratio ($\frac{v_i}{w_i}$)** is optimal for Fractional Knapsack.
  - Why sorting by value alone or weight alone fails.
  - Comparing Fractional Knapsack (Greedy, $O(n \log n)$) vs. 0/1 Knapsack (DP, $O(nW)$).
  - Step-by-step tracing of remaining capacity and fractional value addition.
- **Prerequisites:** Sorting ($O(n \log n)$), Greedy Choice Property, and Exchange Argument (Subtopic 1).

---

### 2. Conceptual Teaching

#### Problem Statement
You have a knapsack (bag) with weight capacity $W$, and $n$ divisible items. Item $i$ has total weight $w_i > 0$ and total value $v_i > 0$.
- You may take **any fraction $x_i \in [0, 1]$** of item $i$, paying weight $w_i x_i$ and earning value $v_i x_i$.
- **Goal:** Maximize total value $\sum_{i=1}^{n} v_i x_i$ subject to $\sum_{i=1}^{n} w_i x_i \le W$.

#### Real-World Analogy
Imagine filling a 10 kg backpack in a spice/metal shop where everything is sold in **loose powder** (saffron, cardamom, pepper) rather than sealed bricks. You don't care about the total price of a 10 kg sack vs. a 2 kg sack—you care about the **price per kg**! You fill your bag with as much of the highest price-per-kg powder as possible, and if the bag gets full partway through a sack, you just scoop the fraction that fits.

#### Why Simpler Greedy Rules Fail
Suppose capacity $W = 10$, with 2 items:
- Item A: $w = 10,\; v = 50$ (ratio $= 5/\text{kg}$)
- Item B: $w = 6,\; v = 42$ (ratio $= 7/\text{kg}$), and Item C: $w = 4,\; v = 24$ (ratio $= 6/\text{kg}$).
1. **Pick highest value $v_i$ first — FAILS:** Picks Item A ($w=10, v=50$), missing B + C ($w=10, v=66$).
2. **Pick lightest weight $w_i$ first — FAILS:** Suppose Item X has $w=2, v=2$ (ratio $1$) and Item Y has $w=10, v=100$ (ratio $10$) with $W=10$. Picking lightest X first wastes 2 kg for only ₹2, giving $2 + 80 = 82$ instead of $100$!

#### The Optimal Greedy Rule: Highest Value-to-Weight Ratio $\left(\frac{v_i}{w_i}\right)$
**Algorithm:**
1. Compute ratio $r_i = \frac{v_i}{w_i}$ (value per unit weight) for each item $i$.
2. Sort items in **descending** order of $r_i$.
3. Scan through the sorted items while remaining capacity $W_{\text{rem}} > 0$:
   - If $w_i \le W_{\text{rem}}$: take the **entire** item ($x_i = 1$), add $v_i$ to total value, and set $W_{\text{rem}} \leftarrow W_{\text{rem}} - w_i$.
   - Else ($w_i > W_{\text{rem}}$): take the **fraction** $x_i = \frac{W_{\text{rem}}}{w_i}$, add $v_i \cdot \frac{W_{\text{rem}}}{w_i} = r_i \cdot W_{\text{rem}}$ to total value, set $W_{\text{rem}} = 0$, and **stop**.

**Why It Works (Exchange Proof):**
Suppose items are sorted $r_1 \ge r_2 \ge \dots \ge r_n$. If $\sum w_i \le W$, taking all items is obviously optimal. Otherwise, any optimal solution fills the entire capacity $W$. Suppose an optimal packing $O$ does *not* take as much of item $1$ (the highest-ratio item) as possible—say $\Delta > 0$ weight of item $1$ is left unused, while $O$ uses weight from lower-ratio items $j > 1$. Removing $\Delta$ total weight of those lower-ratio items (losing at most $r_j \cdot \Delta$) and replacing it with $\Delta$ weight of item $1$ (gaining $r_1 \cdot \Delta \ge r_j \cdot \Delta$) keeps total weight $= W$ and never decreases total value! Repeating this converts $O$ into the greedy solution.

#### Step-by-Step Numerical Trace (Extending the GATE 2018 Dataset!)
Using the exact items from GATE 2018 with $W = 11\text{ Kgs}$, **now assuming items CAN be split**:
- Item 1: $w=10, v=60 \implies r_1 = \frac{60}{10} = 6$
- Item 2: $w=7, v=28 \implies r_2 = \frac{28}{7} = 4$
- Item 3: $w=4, v=20 \implies r_3 = \frac{20}{4} = 5$
- Item 4: $w=2, v=24 \implies r_4 = \frac{24}{2} = 12$

1. **Sort descending by ratio:** Item 4 ($12$) $\rightarrow$ Item 1 ($6$) $\rightarrow$ Item 3 ($5$) $\rightarrow$ Item 2 ($4$).
2. **Pack greedily ($W_{\text{rem}} = 11$):**
   - **Item 4** ($w=2, v=24$): $2 \le 11 \implies$ take $100\%$. Value $= 24$, $W_{\text{rem}} = 11 - 2 = 9$.
   - **Item 1** ($w=10, v=60, r=6$): $10 > 9 \implies$ take fraction $x_1 = \frac{9}{10}$.
     - Value added $= \frac{9}{10} \times 60 = 9 \times 6 = 54$.
     - $W_{\text{rem}} = 0 \implies$ **Stop**.
3. **Total Fractional Knapsack Value:** $24 + 54 = \mathbf{78}$.
   - *Compare all three on the same data ($W=11$):*
     - 0/1 Greedy (no split): **44**
     - 0/1 Optimal (DP): **60**
     - Fractional Optimal (Greedy): **78** (always $\ge$ 0/1 Optimal!)

---

### 3. GATE-Level Depth

#### Time & Space Complexity
- Computing $n$ ratios: $O(n)$.
- Sorting $n$ items by ratio: **$O(n \log n)$**.
- Linear greedy scan: $O(n)$.
- **Standard Total Time:** **$O(n \log n)$** (Auxiliary Space: $O(1)$ if sorted in-place, or $O(n)$ to store ratios/indices).
- **Theoretical Optimization (GATE Depth):** Using a linear-time selection algorithm (**median-of-medians / weighted median**), Fractional Knapsack can be solved in **$O(n)$** worst-case time without sorting! (However, standard textbook/exam answers expect **$O(n \log n)$** unless linear-time selection is explicitly mentioned.)

#### Fractional Knapsack vs. 0/1 Knapsack
| Property | Fractional Knapsack | 0/1 Knapsack |
| :--- | :--- | :--- |
| Splitting items allowed? | **Yes** ($x_i \in [0, 1]$) | **No** ($x_i \in \{0, 1\}$) |
| Greedy Choice Property holds? | **Yes** (by $v_i/w_i$) | **No** |
| Best Standard Paradigm | **Greedy** | **Dynamic Programming** |
| Standard Time Complexity | **$O(n \log n)$** (or $O(n)$ with weighted median) | **$O(nW)$** (pseudo-polynomial) |
| Optimal Value Relation | $\text{Opt}_{\text{Fractional}} \ge \text{Opt}_{\text{0/1}}$ always | Lower bound is $\text{Greedy}_{\text{0/1}}$ |

#### Edge Cases
1. **$\sum_{i=1}^n w_i \le W$:** All items fit completely ($x_i = 1$ for all $i$); no sorting needed ($O(n)$).
2. **Ties in ratio $v_i/w_i$:** Breaking ties in any order produces the **exact same optimal total value** (though different fractions of tied items might be selected).
3. **At most ONE item is ever split:** In the greedy optimal solution, every chosen item has $x_i = 1$ except possibly the very last item taken, which may have $0 < x_k < 1$.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ Context — GATE CSE 2018 (Q48, NAT, 2 Marks)
*Note:* In **GATE CSE 2018**, the examiners tested the Fractional Knapsack greedy heuristic (descending $v_i / w_i$ sorting) on an indivisible (0/1) instance (`no item may be split`) to prove why the Fractional Knapsack greedy rule breaks when splitting is forbidden:
- Using the ratio order `Item 4 (12) -> Item 1 (6) -> Item 3 (5) -> Item 2 (4)` on $W = 11$:
  - **Fractional Knapsack optimal** $= 24 + \frac{9}{10}(60) = \mathbf{78}$.
  - **0/1 Optimal ($V_{\text{opt}}$)** $= \mathbf{60}$ (Item 1 alone).
  - **0/1 Greedy ($V_{\text{greedy}}$)** $= 24 + 20 = \mathbf{44}$ (Item 4 + Item 3).
  - Difference requested in GATE 2018: $V_{\text{opt}} - V_{\text{greedy}} = 60 - 44 = \mathbf{16}$. *(Full step-by-step trace is in Subtopic 1 above.)*

---

### 5. Common Mistakes & Traps
1. **Trap: Applying Fractional Knapsack greedy to 0/1 Knapsack.**
   - Always check whether the problem allows splitting items!
2. **Trap: Sorting by $v_i$ or $w_i$ instead of $v_i / w_i$.**
   - Ratio per unit weight is the *only* greedy metric that maximizes value per kg of capacity spent.
3. **Trap: Rounding down the fractional item when splitting IS allowed.**
   - Take the exact fraction $\frac{W_{\text{rem}}}{w_i} \times v_i$, not an integer truncation.

---

### 6. Revision Notes (Subtopic 3 — Fractional Knapsack)
- **Rule:** Sort in descending order of **$\frac{v_i}{w_i}$** and fill greedily; split at most the last item.
- **Complexity:** **$O(n \log n)$** (sorting), theoretically **$O(n)$** (weighted median).
- **Relationship:** $\text{Value}_{\text{Fractional}} \ge \text{Value}_{\text{0/1 Opt}} \ge \text{Value}_{\text{0/1 Greedy}}$.
- **Must understand thoroughly before moving on:**
  - Counterexamples showing why highest value alone and lightest weight alone fail.
  - Why fractional splitting preserves the Greedy Choice Property while 0/1 breaks it.
  - Why at most one item is fractionally split.

---

## Subtopic 4: Job Sequencing with Deadlines

### 1. Subtopic Importance
- **GATE CSE Importance:** High. Directly named in the official GATE CSE syllabus and tested via step-by-step scheduling traces (such as the classic linked 4-mark question in GATE 2005) and time-complexity analysis ($O(n^2)$ vs. $O(n \log n)$ with Union-Find).
- **Frequently Tested Concepts:**
  - Sorting by descending profit **and** placing each job in the **latest free slot $\le d_i$**.
  - Why placing in the earliest slot fails.
  - Standard $O(n^2)$ vs. Disjoint-Set $O(n \log n)$ complexity.
- **Prerequisites:** Sorting ($O(n \log n)$), Greedy Choice Property, and Disjoint Set Union (optional for optimization).

---

### 2. Conceptual Teaching

#### Problem Statement
You have $n$ jobs $J_1, J_2, \dots, J_n$ and **one** machine/processor:
- Every job takes **exactly $1$ unit of time** to complete.
- Job $J_i$ has an integer **deadline $d_i \ge 1$** and a **profit $p_i > 0$**.
- Profit $p_i$ is earned **only if** $J_i$ finishes on or before time $d_i$ (meaning it can be placed in any unit slot $t \in \{1, 2, \dots, d_i\}$, where slot $t$ represents interval $[t-1, t]$).
- **Goal:** Select a subset of jobs and schedule them (one job per slot) to **maximize total profit**.

#### Real-World Analogy
You are a freelancer with 1-hour gigs. Each gig pays a fee $p_i$ if completed by hour $d_i$. You can only do one gig per hour, and you are allowed to skip low-paying gigs. Naturally, you prioritize the highest-paying gigs first—and schedule each one as close to its deadline as possible so earlier hours stay free for urgent gigs!

#### Two Golden Rules of the Greedy Algorithm
1. **Sort jobs in descending order of profit $p_i$.**
2. **Place each job in the LATEST available slot $t \le \min(n, d_i)$:**
   - Why *latest* instead of *earliest*?
   - *Counterexample if we used earliest slot:* Suppose $J_1$ has $(p=100, d=2)$ and $J_2$ has $(p=50, d=1)$.
     - If $J_1$ takes Slot $1$ ($[0,1]$), then $J_2$ (deadline $1$) has no free slot and is lost! Total profit $= 100$.
     - If $J_1$ takes Slot $2$ ($[1,2]$, as late as possible), then $J_2$ takes Slot $1$ ($[0,1]$). Both finish on time! Total profit $= \mathbf{150}$.
   - Placing a job as late as possible never hurts that job and maximally preserves early slots for tighter-deadline jobs!

#### Step-by-Step Numerical Trace
Consider $5$ jobs:
$J_1(p=100, d=2),\; J_2(p=19, d=1),\; J_3(p=27, d=2),\; J_4(p=25, d=1),\; J_5(p=15, d=3)$.

1. **Sort descending by profit:**
   $J_1(100, 2) \rightarrow J_3(27, 2) \rightarrow J_4(25, 1) \rightarrow J_2(19, 1) \rightarrow J_5(15, 3)$.
2. **Maximum usable slots:** $\min(5, \max d_i) = \min(5, 3) = 3$ slots: `Slot 1 [0,1]`, `Slot 2 [1,2]`, `Slot 3 [2,3]`.
3. **Allocate greedily (latest free slot $\le d_i$):**
   - $J_1(100, 2)$: Slot 2 free $\implies$ **Slot 2** = $J_1$.
   - $J_3(27, 2)$: Slot 2 taken; Slot 1 free $\implies$ **Slot 1** = $J_3$.
   - $J_4(25, 1)$: Slot 1 taken $\implies$ **Drop $J_4$**.
   - $J_2(19, 1)$: Slot 1 taken $\implies$ **Drop $J_2$**.
   - $J_5(15, 3)$: Slot 3 free $\implies$ **Slot 3** = $J_5$.
4. **Optimal Schedule:** `J3 -> J1 -> J5`, **Maximum Profit** $= 27 + 100 + 15 = \mathbf{142}$.

---

### 3. GATE-Level Depth

#### Time & Space Complexity
1. **Standard Array Implementation:**
   - Sorting $n$ jobs by profit: $O(n \log n)$.
   - Let $d_{\max} = \min(n, \max d_i)$. For each job, scanning backward from $\min(n, d_i)$ down to $1$ takes up to $O(d_{\max})$ time.
   - Total time: $O(n \log n + n \cdot d_{\max}) = \mathbf{O(n^2)}$ in the worst case (when deadlines are $\Theta(n)$).
   - Space: $O(d_{\max}) = O(n)$ for the slot array.
2. **Disjoint Set (Union-Find) Optimization:**
   - Keep `parent[t]` pointing to the greatest free slot $\le t$. When slot $t$ is filled, `Union(t-1, t)` (with path compression) links $t$ to `Find(t-1)`.
   - Slot lookup becomes $O(\alpha(n)) \approx O(1)$ amortized, reducing total time to **$O(n \log n)$** (dominated by sorting!).

#### Edge Cases & Limitations
- **Deadlines larger than $n$ ($d_i > n$):** Since we have only $n$ unit-time jobs, any schedule uses at most $n$ slots. So a job with deadline $d_i > n$ can simply be clamped to $\min(n, d_i)$.
- **Non-unit processing times:** If job $i$ takes duration $t_i \ne 1$, the greedy algorithm **fails** and the problem becomes NP-hard (solvable via Dynamic Programming in pseudo-polynomial time).
- **Ties in profit:** If two jobs have equal profit $p_i = p_j$, breaking the tie in *either* order yields the exact same maximum total profit.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2005, Q84a & Q84b (Linked Answer, 4 Marks)
**Concept Tested:** Tracing Job Sequencing with Deadlines to find skipped jobs and maximum profit.

**Question:**
We are given 9 tasks $T_1, T_2, \dots, T_9$. The execution of each task requires one unit of time. We can execute one task at a time. Each task $T_i$ has a profit $P_i$ and a deadline $d_i$. Profit $P_i$ is earned if the task is completed before the end of the $d_i^{\text{th}}$ unit of time.

| Task | $T_1$ | $T_2$ | $T_3$ | $T_4$ | $T_5$ | $T_6$ | $T_7$ | $T_8$ | $T_9$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Profit ($P_i$)** | 15 | 20 | 30 | 18 | 18 | 10 | 23 | 16 | 25 |
| **Deadline ($d_i$)** | 7 | 2 | 5 | 3 | 4 | 5 | 2 | 7 | 3 |

- **84a:** Are all tasks completed in the schedule that gives maximum profit?
  (A) All tasks are completed $\quad$ (B) $T_1$ and $T_2$ are left out $\quad$ (C) $T_1$ and $T_8$ are left out $\quad$ (D) $T_4$ and $T_6$ are left out
- **84b:** What is the maximum profit earned?
  (A) 147 $\quad$ (B) 165 $\quad$ (C) 167 $\quad$ (D) 175

**Step-by-Step Solution:**
1. **Sort descending by profit $P_i$:**
   - $T_3(30, d=5)$
   - $T_9(25, d=3)$
   - $T_7(23, d=2)$
   - $T_2(20, d=2)$
   - $T_4(18, d=3)$ and $T_5(18, d=4)$ *(tied at 18)*
   - $T_8(16, d=7)$
   - $T_1(15, d=7)$
   - $T_6(10, d=5)$

2. **Allocate slots $1 \dots 7$ (latest free slot $\le d_i$):**
   - $T_3(30, 5) \rightarrow$ **Slot 5** (`[4,5]`)
   - $T_9(25, 3) \rightarrow$ **Slot 3** (`[2,3]`)
   - $T_7(23, 2) \rightarrow$ **Slot 2** (`[1,2]`)
   - $T_2(20, 2) \rightarrow$ Slot 2 full $\rightarrow$ **Slot 1** (`[0,1]`)
   - $T_4(18, 3) \rightarrow$ Slots 3, 2, 1 all full $\rightarrow$ **Drop $T_4$**
   - $T_5(18, 4) \rightarrow$ **Slot 4** (`[3,4]`) *(Note: even if $T_5$ were checked before $T_4$, $T_5$ takes Slot 4 and $T_4$ still has no free slot $\le 3$!)*
   - $T_8(16, 7) \rightarrow$ **Slot 7** (`[6,7]`)
   - $T_1(15, 7) \rightarrow$ Slot 7 full $\rightarrow$ **Slot 6** (`[5,6]`)
   - $T_6(10, 5) \rightarrow$ Slots 1..5 all full $\rightarrow$ **Drop $T_6$**

3. **Check answers:**
   - **Tasks left out:** $T_4$ and $T_6$ $\implies$ **84a: (D)**
   - **Maximum Profit:** $30 + 25 + 23 + 20 + 18 + 16 + 15 = \mathbf{147}$ $\implies$ **84b: (A)**

---

### 5. Common Mistakes & Traps
1. **Trap: Scheduling jobs in the *earliest* available slot instead of the *latest* available slot $\le d_i$.**
   - Scheduling earliest blocks tighter-deadline jobs that arrive later in the sorted list.
2. **Trap: Thinking jobs must be ordered by deadline instead of profit.**
   - Sorting by earliest deadline ignores profits! You must sort by **descending profit**, then schedule as **late as possible**.
3. **Trap: Creating an array of size $\max d_i$ when $\max d_i \gg n$.**
   - Clamp slot count to $\min(n, \max d_i)$ so space stays $O(n)$.

---

### 6. Revision Notes (Subtopic 4 — Job Sequencing with Deadlines)
- **Assumption:** Unit processing time ($1$ unit per job), 1 processor.
- **Greedy rule:** Sort **descending by profit**, place each job in the **latest free slot $\le \min(n, d_i)$**.
- **Complexity:** **$O(n^2)$** standard array scan; **$O(n \log n)$** using Disjoint Set (Union-Find).
- **Must understand thoroughly before moving on:**
  - Why latest-slot placement is required (counterexample if placed in earliest slot).
  - Why sorting by profit works for unit-time jobs but fails for arbitrary job durations.
  - How Union-Find improves slot lookup from $O(n)$ to $O(\alpha(n))$.

---

## Subtopic 5: Huffman Coding

### 1. Subtopic Importance
- **GATE CSE Importance:** **Highest-frequency Greedy subtopic in GATE CSE** (tested repeatedly — e.g., GATE 2007, 2017, 2021).
- **Frequently Tested Concepts:**
  - Constructing the optimal prefix-free binary tree from probabilities or character frequencies.
  - Computing average code length ($L_{\text{avg}}$) and total encoded message bits.
  - Tree properties (full binary tree, $2n-1$ nodes, max code length $n-1$ on Fibonacci/power-of-2 weights).
  - Complexity ($O(n \log n)$ with Min-Heap vs. $O(n)$ with two queues if already sorted).
- **Prerequisites:** Binary trees (full binary tree, depth), Binary Min-Heaps, and Greedy Choice Property (Subtopic 1).

---

### 2. Conceptual Teaching

#### Why Variable-Length Prefix Codes?
In fixed-length encoding (like 8-bit ASCII), every character uses the same number of bits—wasting space on frequent letters like `'e'` and `'a'`. To compress data losslessly, we want **shorter bitstrings for frequent characters** and **longer bitstrings for rare characters**.

#### What is a Prefix-Free Code (Prefix Code)?
A binary code is **prefix-free** if **no codeword is a prefix of any other codeword**.
- *Valid prefix code:* `a = 0, b = 10, c = 110, d = 111`. Reading `101100` left-to-right is **unambiguous**: `10 | 110 | 0` $\to$ `bca`.
- *Invalid (non-prefix) code:* `a = 0, b = 1, c = 01`. Reading `01` is ambiguous (`ab` or `c`?).
- **Tree Equivalence:** A binary code is prefix-free **if and only if** characters are placed **strictly at the leaves** of a binary tree (`0` = left edge, `1` = right edge). Since no leaf is an ancestor of another leaf, no codeword can ever be a prefix of another!

#### Huffman's Greedy Algorithm (Bottom-Up Merging)
Given $n$ characters with frequencies/probabilities $f_1, f_2, \dots, f_n$:
1. Create $n$ leaf nodes (one per character) and insert all $n$ into a **Min-Heap** keyed by frequency.
2. Repeat **$n - 1$ times** (until only 1 root remains):
   - `Extract-Min` the two nodes $x$ and $y$ with the **smallest** frequencies.
   - Create a new internal node $z$ with frequency $f(z) = f(x) + f(y)$, and set $x, y$ as its left and right children.
   - `Insert` $z$ back into the Min-Heap.
3. Label left edges `0` and right edges `1`. The path from root to leaf $i$ gives character $i$'s codeword of length $l_i$ (its depth).

#### Why Does This Greedy Rule Work?
1. **Optimal trees are full binary trees:** Any internal node with only 1 child can be deleted by promoting its child, reducing codeword lengths without losing the prefix-free property.
2. **Greedy Choice Lemma:** There always exists an optimal prefix tree in which the **two lowest-frequency** characters are siblings at the **maximum depth**. (If any higher-frequency character sat deeper than a lower-frequency one, swapping them would strictly decrease $\sum f_i l_i$.)

#### Two Equivalent Cost Formulas
1. **By Leaf Depths:**
   $$L_{\text{avg}} = \sum_{i=1}^{n} p_i \cdot l_i \quad (\text{bits/char}), \qquad \text{Total Bits} = \sum_{i=1}^{n} f_i \cdot l_i$$
2. **Internal-Node Sum Shortcut:**
   $$\text{Total Bits} = \sum_{z \in \text{internal nodes}} f(z)$$
   *(Why? Every leaf $i$ at depth $l_i$ has exactly $l_i$ internal ancestors, so $f_i$ gets added into $f(z)$ once for each of its $l_i$ ancestors!)*

---

### 3. GATE-Level Depth

#### Time & Space Complexity
- **General Unsorted Input (Binary Min-Heap):**
  - Build Min-Heap: $O(n)$.
  - $n - 1$ iterations $\times$ (`2 Extract-Min` + `1 Insert`, each $O(\log n)$) $= O(n \log n)$.
  - **Total Time:** **$O(n \log n)$**, **Space:** **$O(n)$**.
- **Pre-Sorted Input (Two-Queue Optimization — GATE Favorite!):**
  - Maintain Queue 1 (sorted original leaves) and Queue 2 (newly created internal nodes, which automatically emerge in non-decreasing order!).
  - At each step, pick the two smallest from the fronts of Queue 1 and Queue 2 in **$O(1)$** time!
  - **Total Time:** **$O(n)$**!

#### Structural Properties of Huffman Trees
1. **Full Binary Tree:** Every internal node has **exactly 2 children** (for $n \ge 2$).
2. **Exact Node Counts:** For $n$ distinct characters ($n \ge 2$):
   - Leaves $= n$
   - Internal nodes $= n - 1$
   - Total nodes $= 2n - 1$
3. **Worst-Case (Maximum) Codeword Length:**
   - Can be as large as **$n - 1$** (an unbalanced caterpillar tree!), which happens when frequencies grow at least as fast as **Fibonacci numbers** ($1, 1, 2, 3, 5, 8, \dots$) or **powers of 2** ($\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \dots$).
4. **Non-Uniqueness of Codes vs. Uniqueness of Cost:**
   - Different `0/1` branch conventions or tie-breaks produce different codewords, **but** the minimum weighted path length $\sum f_i l_i$ is always **unique**.

#### Connections to Other GATE Subjects
- **Data Structures (Optimal Merge Pattern):** Merging $n$ sorted files of sizes $f_1, \dots, f_n$ two at a time with minimum total record comparisons/moves uses the **exact same** Huffman tree algorithm!

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2007 (MCQ, 2 Marks)
**Concept Tested:** Building a Huffman tree on dyadic probabilities and computing average length.

**Question:**
Suppose the letters $a, b, c, d, e, f$ have probabilities $\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \frac{1}{16}, \frac{1}{32}, \frac{1}{32}$ respectively. What is the average length of the Huffman codes?
(A) 3 $\quad$ (B) 2.1875 $\quad$ (C) 2.25 $\quad$ (D) 1.9375

**Step-by-Step Solution:**
1. Merge the two smallest: $e\left(\frac{1}{32}\right) + f\left(\frac{1}{32}\right) = \frac{1}{16}$.
2. Merge $\frac{1}{16} + d\left(\frac{1}{16}\right) = \frac{1}{8}$.
3. Merge $\frac{1}{8} + c\left(\frac{1}{8}\right) = \frac{1}{4}$.
4. Merge $\frac{1}{4} + b\left(\frac{1}{4}\right) = \frac{1}{2}$.
5. Merge $\frac{1}{2} + a\left(\frac{1}{2}\right) = 1$.
6. Codeword lengths (depths): $l_a = 1,\; l_b = 2,\; l_c = 3,\; l_d = 4,\; l_e = 5,\; l_f = 5$.
7. Compute average length:
   $$L_{\text{avg}} = 1\left(\frac{1}{2}\right) + 2\left(\frac{1}{4}\right) + 3\left(\frac{1}{8}\right) + 4\left(\frac{1}{16}\right) + 5\left(\frac{1}{32}\right) + 5\left(\frac{1}{32}\right)$$
   $$L_{\text{avg}} = \frac{16 + 16 + 12 + 8 + 5 + 5}{32} = \frac{62}{32} = \frac{31}{16} = \mathbf{1.9375}$$
   *(Check via internal-node shortcut: $\frac{1}{16} + \frac{1}{8} + \frac{1}{4} + \frac{1}{2} + 1 = \frac{2+4+8+16+32}{32} = \frac{62}{32} = 1.9375$!)*

**Answer:** **(D) 1.9375**

---

#### PYQ 2 — GATE CSE 2017, Set 2 (NAT, 2 Marks)
**Concept Tested:** Expected encoded length for a fixed-size message using Huffman coding.

**Question:**
A message is made up entirely of characters from the set $X = \{P, Q, R, S, T\}$. The table of probabilities for each character is:
$P = 0.22,\; Q = 0.34,\; R = 0.17,\; S = 0.19,\; T = 0.08$.
If a message of $100$ characters over $X$ is encoded using Huffman coding, then the expected length of the encoded message in bits is ______.

**Step-by-Step Solution:**
1. Initial probabilities: $\{0.08(T),\; 0.17(R),\; 0.19(S),\; 0.22(P),\; 0.34(Q)\}$.
2. **Merge 1:** Smallest two are $T(0.08)$ and $R(0.17) \implies \text{node } TR = 0.25$.
   Remaining: $\{0.19(S),\; 0.22(P),\; 0.25(TR),\; 0.34(Q)\}$.
3. **Merge 2:** Smallest two are $S(0.19)$ and $P(0.22) \implies \text{node } SP = 0.41$.
   Remaining: $\{0.25(TR),\; 0.34(Q),\; 0.41(SP)\}$.
4. **Merge 3:** Smallest two are $TR(0.25)$ and $Q(0.34) \implies \text{node } TRQ = 0.59$.
   Remaining: $\{0.41(SP),\; 0.59(TRQ)\}$.
5. **Merge 4:** $SP(0.41) + TRQ(0.59) = 1.00$.
6. Code lengths: $l_S = 2,\; l_P = 2,\; l_Q = 2,\; l_T = 3,\; l_R = 3$.
7. Expected length per character:
   $$L_{\text{avg}} = 2(0.19 + 0.22 + 0.34) + 3(0.08 + 0.17) = 2(0.75) + 3(0.25) = 1.50 + 0.75 = 2.25\text{ bits}$$
   *(Internal-node shortcut check: $0.25 + 0.41 + 0.59 + 1.00 = 2.25$!)*
8. For $100$ characters:
   $$\text{Expected length} = 100 \times 2.25 = \mathbf{225}\text{ bits}$$

**Answer:** **225**

---

#### PYQ 3 — GATE CSE 2021, Set 2 (MCQ, 2 Marks)
**Concept Tested:** Deriving frequencies from a string and handling tie-breaking conditions.

**Question:**
Consider the string `abbccddeee`. Each letter in the string must be assigned a binary code satisfying:
1. No letter's code is a prefix of another letter's code.
2. For any two letters of the same frequency, the earlier letter in dictionary order has code length $\le$ the later letter's code length.
What is the minimum length of the encoded string?
(A) 21 $\quad$ (B) 23 $\quad$ (C) 25 $\quad$ (D) 30

**Step-by-Step Solution:**
1. Count character frequencies in `abbccddeee`:
   $a:1,\; b:2,\; c:2,\; d:2,\; e:3$ (total $10$ characters).
2. Merge smallest two: $a(1)$ and one of $\{b, c, d\}(2)$. To satisfy Condition 2 ($l_b \le l_c \le l_d$), pick **$d(2)$** to sit deeper with $a(1)$:
   - Merge $a(1) + d(2) = 3$ (`ad`). Remaining: $\{2(b),\; 2(c),\; 3(ad),\; 3(e)\}$.
   - Merge $b(2) + c(2) = 4$ (`bc`). Remaining: $\{3(ad),\; 3(e),\; 4(bc)\}$.
   - Merge $ad(3) + e(3) = 6$ (`ade`). Remaining: $\{4(bc),\; 6(ade)\}$.
   - Merge $bc(4) + ade(6) = 10$.
3. Resulting lengths: $l_b = 2,\; l_c = 2,\; l_e = 2,\; l_a = 3,\; l_d = 3$.
   - Check Condition 2 on $\{b, c, d\}$ (all freq $2$): $l_b(2) \le l_c(2) \le l_d(3)$ $\checkmark$.
4. Total encoded length:
   $$1(3) + 2(2) + 2(2) + 2(3) + 3(2) = 3 + 4 + 4 + 6 + 6 = \mathbf{23}\text{ bits}$$
   *(Internal-node shortcut: $3 + 4 + 6 + 10 = 23$!)*

**Answer:** **(B) 23**

---

### 5. Common Mistakes & Traps
1. **Trap: Putting characters on internal nodes.**
   - Characters must be **leaves only**; otherwise the code is NOT prefix-free.
2. **Trap: Forgetting to multiply $L_{\text{avg}}$ by message length $N$ (like $100$ in GATE 2017).**
   - Read carefully whether the question asks for **average bits per character** or **total/expected bits for an $N$-character message**.
3. **Trap: Thinking Huffman Coding is always $O(n \log n)$.**
   - If frequencies are **already sorted**, the two-queue method runs in **$O(n)$** time.
4. **Trap: Using fixed-length $\lceil \log_2 n \rceil$ bits.**
   - Variable-length Huffman coding beats fixed-length coding whenever frequencies are non-uniform!

---

### 6. Revision Notes (Subtopic 5 & Complete Greedy Algorithms Cheat Sheet)
- **Huffman rule:** Repeatedly merge the **two smallest** frequencies ($n-1$ merges) $\rightarrow$ full binary tree with $n$ leaves, $n-1$ internal nodes, $2n-1$ total nodes.
- **Complexity:** **$O(n \log n)$** (Min-Heap); **$O(n)$** if pre-sorted (2 queues).
- **Cost shortcut:** $\sum f_i l_i = \sum_{\text{internal } z} f(z)$ (sum of all merge node values!).
- **Max codeword length:** Up to **$n - 1$** (Fibonacci/power-of-2 frequencies).

#### Master Comparison Table (All Greedy Algorithms)
| Problem | Greedy Criterion | Optimal? | Standard Complexity |
| :--- | :--- | :---: | :--- |
| **Activity Selection** | Earliest finish time ($f_i$) | Yes | $O(n \log n)$ ($O(n)$ if sorted) |
| **Interval Partitioning (Min Rooms)** | Earliest start time + Min-Heap / Sweep-line | Yes | $O(n \log n)$ |
| **Fractional Knapsack** | Highest value-to-weight ratio ($v_i/w_i$) | Yes | $O(n \log n)$ ($O(n)$ via weighted median) |
| **0/1 Knapsack** | Ratio $v_i/w_i$ | **No** (DP needed) | DP: $O(nW)$ |
| **Job Sequencing (Unit Time)** | Descending profit, latest free slot $\le d_i$ | Yes | $O(n^2)$ array, $O(n \log n)$ Union-Find |
| **Huffman Coding** | Merge two minimum frequencies | Yes | $O(n \log n)$ heap, $O(n)$ if pre-sorted |

- **Must understand thoroughly:**
  - Why prefix-free codes correspond to leaf-only binary trees.
  - How the internal-node sum shortcut ($\sum f(z)$) quickly double-checks any Huffman calculation in GATE.
  - Why pre-sorted frequencies reduce Huffman runtime to $O(n)$.
