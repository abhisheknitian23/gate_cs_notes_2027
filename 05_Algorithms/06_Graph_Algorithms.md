# Graph Algorithms

**Subject:** Algorithms  
**Official GATE CSE Syllabus Scope:** BFS, DFS, topological sort, Minimum Spanning Trees (Prim, Kruskal), and shortest paths (Dijkstra, Bellman-Ford, Floyd-Warshall).

---

## 1. Topic Importance (Overall Topic Overview)
- **GATE CSE Weightage & Role:** Graph Algorithms is one of the **most heavily tested topics** in GATE CSE (typically 2–3 questions, 3–6 marks across Algorithms and Data Structures).
- **High-Priority Subtopics (in order of study):**
  1. **Subtopic 1:** Breadth-First Search (BFS) ← *Covered*
  2. **Subtopic 2:** Depth-First Search (DFS), Edge Classification & Topological Sort ← *Covered*
  3. **Subtopic 3:** Minimum Spanning Trees — Kruskal's & Prim's Algorithms ← *Covered*
  4. **Subtopic 4:** Single-Source Shortest Paths — Dijkstra's & Bellman-Ford ← *Covered*
  5. **Subtopic 5:** All-Pairs Shortest Paths — Floyd-Warshall ← *Covered below*
- **Frequently Tested Concepts:**
  - Time complexity differences between **Adjacency List** and **Adjacency Matrix** representations.
  - Properties of BFS/DFS trees (distance bounds, edge types: tree, back, forward, cross).
  - Cut property & cycle property of MSTs, uniqueness of MST, and tracing Prim/Kruskal.
  - Conditions under which Dijkstra fails (negative edges) vs Bellman-Ford / Floyd-Warshall.
- **Prerequisites:**
  - Graph representations (adjacency list vs adjacency matrix)
  - Queues, stacks, recursion, and heaps (priority queues)
  - Greedy & Dynamic Programming basics

---

## Subtopic 1: Breadth-First Search (BFS)

### 2. Conceptual Teaching

#### What is BFS?
**Breadth-First Search (BFS)** explores a graph **level by level** starting from a chosen source vertex $s$:
- First visit $s$ (distance $0$),
- Then visit all vertices at distance $1$ from $s$,
- Then all vertices at distance $2$,
- And so on, until all reachable vertices are visited.

#### Real-World Analogy: Ripples in a Pond
Drop a pebble into still water at point $s$. The circular wave expands outward evenly: every point $1\text{ cm}$ away is reached before any point $2\text{ cm}$ away, and every point $2\text{ cm}$ away is reached before $3\text{ cm}$. That outward wave is BFS.

#### Why a FIFO Queue?
To ensure distance-$1$ vertices are fully processed before distance-$2$ vertices, BFS uses a **First-In, First-Out (FIFO) Queue**:
- Vertices discovered at distance $k$ are pushed to the back of the queue.
- Because the queue is FIFO, all distance-$k$ vertices come out of the front before any distance-$(k+1)$ vertex gets its turn to expand.

#### Critical Rule: Mark Visited When **Enqueuing**, Not When Dequeuing!
If you only mark a vertex `visited` when you pop (dequeue) it, two different parents at level $k$ could both see the same unvisited child at level $k+1$ and push it into the queue multiple times. Marking `visited[v] = true` **the moment $v$ is enqueued** ensures every vertex enters the queue **at most once**.

#### Step-by-Step Numerical Trace
Consider an undirected graph on vertices $\{A, B, C, D, E\}$ with edges:
$(A,B), (A,C), (B,D), (C,D), (C,E)$.
Suppose neighbors are processed in alphabetical order, starting at source $A$.

- **Initialization:**
  - `visited[A] = true`, others `false`
  - `dist[A] = 0`, others $\infty$
  - `Queue = [A]`

- **Step 1:** Dequeue `A`. Neighbors of `A`: `B`, `C` (both unvisited).
  - Enqueue `B`: `visited[B]=true`, `dist[B] = dist[A]+1 = 1`, parent `A`
  - Enqueue `C`: `visited[C]=true`, `dist[C] = dist[A]+1 = 1`, parent `A`
  - `Queue = [B, C]`

- **Step 2:** Dequeue `B`. Neighbors of `B`: `A` (visited), `D` (unvisited).
  - Enqueue `D`: `visited[D]=true`, `dist[D] = dist[B]+1 = 2`, parent `B`
  - `Queue = [C, D]`

- **Step 3:** Dequeue `C`. Neighbors of `C`: `A` (visited), `D` (**already visited!**), `E` (unvisited).
  - Skip `A` and `D` (notice $(C, D)$ becomes a **non-tree edge**!).
  - Enqueue `E`: `visited[E]=true`, `dist[E] = dist[C]+1 = 2`, parent `C`
  - `Queue = [D, E]`

- **Step 4:** Dequeue `D`. Neighbors `B, C` are already visited. `Queue = [E]`.
- **Step 5:** Dequeue `E`. Neighbor `C` is already visited. `Queue = []` (Stop).

**Result:**
- BFS Traversal Order: `A, B, C, D, E`
- Shortest distances from `A`: `d(A)=0, d(B)=1, d(C)=1, d(D)=2, d(E)=2`
- BFS Tree Edges: `(A,B), (A,C), (B,D), (C,E)`; Non-tree edge: `(C,D)`

---

### 3. GATE-Level Depth

#### Time & Space Complexity (Important GATE Distinction!)
1. **Using Adjacency List:**
   - Every reachable vertex is enqueued and dequeued **at most once** $\implies O(V)$ queue operations.
   - When vertex $u$ is dequeued, we scan its adjacency list of length $\deg(u)$.
   - Total edge-list inspections across the entire run:
     $$\sum_{u \in V} \deg(u) = \begin{cases} 2|E| & \text{if undirected} \\ |E| & \text{if directed} \end{cases} = \Theta(E)$$
   - Plus initialization of `visited[]` and `dist[]` takes $O(V)$.
   - **Total Time:** **$O(V + E)$** (for connected/full-graph traversal; if the graph is disconnected and BFS is called from every unvisited vertex, it still takes $O(V + E)$).
   - **Space Complexity:** $O(V)$ for `visited[]`, `dist[]`, `parent[]`, and Queue (excluding graph storage).

2. **Using Adjacency Matrix:**
   - To find neighbors of each dequeued vertex $u$, we must scan an entire row of length $|V|$.
   - Since up to $|V|$ vertices are dequeued, row scans take $|V| \times |V| = O(V^2)$ time regardless of how few edges exist!
   - **Total Time:** **$O(V^2)$**.

#### Why BFS Gives Shortest Paths in Unweighted Graphs
- All edges have weight $1$.
- Every vertex in the queue has distance $d$ or $d+1$ for some integer $d \ge 0$, and distances in the queue are monotonically non-decreasing (first all $d$'s, then all $(d+1)$'s).
- Therefore, the first time a vertex $v$ is discovered from $u$, $u$ must have the minimum possible distance to reach $v$, so `dist[v] = dist[u] + 1` is guaranteed to be the shortest path length from $s$ to $v$.

#### Edge Properties in a BFS Tree
1. **Undirected Graph:**
   - For **any** edge $(u, v) \in E$ (whether tree or non-tree):
     $$|d(u) - d(v)| \le 1 \quad \Longleftrightarrow \quad d(u) - d(v) \in \{-1, 0, +1\}$$
   - *Proof:* Shortest path to $v$ can extend via $(u,v)$ from $u$: $d(v) \le d(u)+1 \implies d(v)-d(u) \le 1$. By symmetry, $d(u) \le d(v)+1 \implies d(u)-d(v) \le 1$. Hence $|d(u)-d(v)| \le 1$.
   - Thus, non-tree edges in an undirected BFS tree are **cross edges** (same level, diff $= 0$, or adjacent levels, diff $= \pm 1$). There are **no back edges spanning $\ge 2$ levels**.
2. **Directed Graph:**
   - A BFS tree can have tree edges, back edges, and cross edges, **never forward edges** (if $u$ could jump straight to a descendant $v$ at distance $\ge 2$ below $u$, BFS would have discovered $v$ at distance $d(u)+1$ directly from $u$!).

#### Core GATE Applications of BFS
- Single-source shortest path in **unweighted** graphs ($O(V + E)$).
- Finding **connected components** in undirected graphs.
- **Bipartite graph check (2-coloring):** A graph is bipartite iff it contains no odd-length cycle. In BFS, an odd cycle exists iff there is a non-tree edge $(u, v)$ with $d(u) = d(v)$ (both endpoints at the same level!).

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2015, Set 1 (MCQ, 1 Mark)
**Concept Tested:** Distance bounds on non-tree edges in an undirected BFS tree.

**Question:**
Let $G = (V, E)$ be a simple undirected graph, and $s$ be a particular vertex in it called the source. For $x \in V$, let $d(x)$ denote the shortest distance in $G$ from $s$ to $x$. A breadth-first search (BFS) is performed starting at $s$. Let $T$ be the resultant BFS tree. If $(u, v)$ is an edge of $G$ that is not in $T$, then which one of the following CANNOT be the value of $d(u) - d(v)$?
(A) $-1$ $\quad$ (B) $0$ $\quad$ (C) $1$ $\quad$ (D) $2$

**Step-by-Step Solution:**
1. Since $G$ is undirected and $d(x)$ is the shortest path length (edge count) from $s$ to $x$:
   - Taking a shortest path $s \leadsto v$ and appending edge $(v, u)$ gives a path $s \leadsto u$ of length $d(v) + 1$.
   - Since $d(u)$ is the *shortest* distance to $u$, we must have:
     $$d(u) \le d(v) + 1 \implies d(u) - d(v) \le 1$$
2. Symmetrically, taking a shortest path $s \leadsto u$ and appending $(u, v)$ gives:
   $$d(v) \le d(u) + 1 \implies d(u) - d(v) \ge -1$$
3. Therefore, $-1 \le d(u) - d(v) \le 1$, so $d(u) - d(v)$ can only be $-1, 0,$ or $1$ (all three are achievable by non-tree edges).
4. It **cannot** be $2$.

**Answer:** **(D) 2**

---

#### PYQ 2 — GATE CSE 2016, Set 2 (NAT, 2 Marks)
**Concept Tested:** Level-by-level exploration order of BFS on a binary tree.

**Question:**
Breadth First Search (BFS) is started on a binary tree beginning from the root vertex. There is a vertex $t$ at a distance $4$ from the root. If $t$ is the $n$-th vertex in this BFS traversal, then the maximum possible value of $n$ is ______.

**Step-by-Step Solution:**
1. Let the root be at level (distance) $0$. Vertex $t$ is at level $4$.
2. Because BFS explores vertices strictly in **non-decreasing order of distance** from the root:
   - All vertices at levels $0, 1, 2, 3$ are visited **before** any vertex at level $4$.
   - No vertex at level $\ge 5$ can ever be visited before vertex $t$ (level $4$).
3. To maximize $n$ (the position of $t$ in the BFS sequence):
   - Make every level $0, 1, 2, 3, 4$ **completely full** (every node has 2 children up to level 3).
   - Visit $t$ as the **very last** vertex of level $4$.
4. Count the maximum number of nodes at each level of a binary tree:
   - Level 0: $2^0 = 1$
   - Level 1: $2^1 = 2$
   - Level 2: $2^2 = 4$
   - Level 3: $2^3 = 8$
   - Level 4: $2^4 = 16$
5. Sum across levels $0$ to $4$:
   $$n_{\max} = 1 + 2 + 4 + 8 + 16 = 2^{4+1} - 1 = 32 - 1 = \mathbf{31}$$

**Answer:** **31**

---

### 5. Common Mistakes & Traps
1. **Trap: Marking `visited` upon dequeue instead of enqueue.**
   - Causes the same vertex to be pushed multiple times into the queue and ruins the $O(V+E)$ guarantee.
2. **Trap: Thinking BFS gives shortest paths in weighted graphs.**
   - BFS only minimizes the **number of edges** (unweighted shortest path). On weighted graphs, a path with more edges can have a smaller total weight!
3. **Trap: Blindly writing "$O(V+E)$" when the graph uses an Adjacency Matrix.**
   - With an adjacency matrix, BFS takes **$O(V^2)$** even on sparse graphs!
4. **Trap: Forgetting that disconnected graphs need an outer loop over all vertices.**
   - A single `BFS(s)` only visits the connected component of $s$.

---

### 6. Revision Notes (Subtopic 1 — BFS)
- **Data structure:** FIFO Queue; mark `visited[v] = true` **at enqueue time**.
- **Time complexity:**
  - Adjacency List: **$O(V + E)$**
  - Adjacency Matrix: **$O(V^2)$**
- **Space complexity:** $O(V)$ auxiliary space.
- **Unweighted shortest path:** BFS finds shortest path (edge count) from source $s$ to all reachable nodes.
- **Undirected BFS edge bound:** For every edge $(u, v) \in E$, $|d(u) - d(v)| \le 1$, so $d(u) - d(v) \in \{-1, 0, 1\}$.
- **Directed BFS:** Never produces **forward edges**.
- **Must understand thoroughly before moving on:**
  - Why undirected DFS never produces cross or forward edges.
  - Why directed cycle detection needs a GRAY (recursion stack) check, not just `visited`.
  - Why decreasing DFS finish time produces a valid topological ordering.
---
## Subtopic 2: Depth-First Search (DFS), Edge Classification & Topological Sort

### 1. Subtopic Importance
- **GATE CSE Importance:** Very high. DFS edge classification (especially **back edges**), discovery/finishing times, and **Topological Sort** on DAGs are tested regularly in Algorithms and also directly connect to Compiler Design (loops in Control Flow Graphs) and Operating Systems (cycle detection for deadlocks).
- **Frequently Tested Concepts:**
  - Identifying which edge types exist in **directed vs. undirected** DFS trees.
  - Cycle detection using back edges.
  - Computing discovery ($d[u]$) and finishing ($f[u]$) timestamps and applying the Parenthesis Theorem.
  - Counting valid topological orderings or finding a topological sort via DFS finish times / Kahn's algorithm.

---

### 2. Conceptual Teaching

#### What is DFS?
**Depth-First Search (DFS)** explores as **deep** as possible down one path until it hits a dead end (no unvisited neighbors left), and then **backtracks** to the most recent vertex that still has unexplored neighbors.

#### Real-World Analogy: Exploring a Maze
Suppose you walk into a maze with a piece of chalk:
- At every intersection, pick an unexplored corridor and keep walking forward.
- When you hit a dead end, walk backward (backtrack) to the last intersection and try the next unexplored corridor.
- You never teleport across branches — you completely finish one branch before trying the next.

#### How DFS Works Mechanically (Stack & 3-Color State)
DFS uses a **LIFO Stack** (either the implicit recursion call stack or an explicit stack).
To classify edges cleanly (following CLRS), we track 3 states (colors) and a global `time` counter starting at $0$:
- **WHITE (Unvisited):** Vertex has not been discovered yet.
- **GRAY (Active / On Recursion Stack):** Vertex was discovered at time $d[u]$, and its neighbors are still being explored.
- **BLACK (Finished):** All neighbors of $u$ have been explored; $u$ finishes at time $f[u]$.

#### Step-by-Step Numerical Trace (Directed Graph)
Consider directed graph on $\{A, B, C, D\}$ with adjacency lists in alphabetical order:
- $A \to B, C, D$
- $B \to D$
- $C \to D$
- $D \to A$

Start `DFS(A)` with `time = 0`:
1. `time = 1`: Discover `A` $\rightarrow$ `color[A] = GRAY`, $d[A] = 1$.
2. Explore `A -> B`: `B` is WHITE $\implies$ **Tree Edge** `(A, B)`.
   - `time = 2`: Discover `B` $\rightarrow$ `GRAY`, $d[B] = 2$.
3. Explore `B -> D`: `D` is WHITE $\implies$ **Tree Edge** `(B, D)`.
   - `time = 3`: Discover `D` $\rightarrow$ `GRAY`, $d[D] = 3$.
4. Explore `D -> A`: `A` is **GRAY** (currently active on stack — an ancestor!) $\implies$ **Back Edge** `(D, A)`.
5. `D` has no more neighbors $\rightarrow$ `time = 4`: Finish `D` (`BLACK`, $f[D] = 4$).
6. Return to `B`; no more neighbors $\rightarrow$ `time = 5`: Finish `B` (`BLACK`, $f[B] = 5$).
7. Return to `A`; next neighbor `C` is WHITE $\implies$ **Tree Edge** `(A, C)`.
   - `time = 6`: Discover `C` $\rightarrow$ `GRAY`, $d[C] = 6$.
8. Explore `C -> D`: `D` is **BLACK**, and $d[C] = 6 > d[D] = 3$ ($D$ is neither ancestor nor descendant of $C$) $\implies$ **Cross Edge** `(C, D)`.
9. `C` has no more neighbors $\rightarrow$ `time = 7`: Finish `C` (`BLACK`, $f[C] = 7$).
10. Return to `A`; next neighbor `D` is **BLACK**, and $d[A] = 1 < d[D] = 3$ ($D$ is a proper descendant of $A$) $\implies$ **Forward Edge** `(A, D)`.
11. `A` has no more neighbors $\rightarrow$ `time = 8`: Finish `A` (`BLACK`, $f[A] = 8$).

**Summary of Timestamps:**
- $A: [1, 8]$, $B: [2, 5]$, $D: [3, 4]$, $C: [6, 7]$

#### What is Topological Sort?
A **topological sort** of a **Directed Acyclic Graph (DAG)** is a linear ordering of all vertices such that for every directed edge $u \to v$, vertex $u$ appears **before** $v$ in the ordering.
- *Analogy:* Course prerequisites or build dependencies (`Step A` must finish before `Step B`).
- *Existence theorem:* A directed graph has a topological order **if and only if** it is a **DAG** (has no directed cycles).

**Two Standard Algorithms:**
1. **DFS Finish-Time Method:**
   - Run DFS on the DAG.
   - Whenever a vertex finishes (`BLACK`), insert it at the **front** of a list (or push onto a stack).
   - Final order = vertices sorted in **decreasing order of finish time $f[u]$**.
   - *Why it works:* For every edge $u \to v$ in a DAG, there are no back edges. When DFS inspects $u \to v$, $v$ is either WHITE (becomes a descendant of $u$, so $f[v] < f[u]$) or BLACK (already finished before $u$, so $f[v] < f[u]$). Hence $f[u] > f[v]$ for **every** edge $u \to v$!
2. **Kahn's Algorithm (In-degree / Queue-based):**
   - Compute `in_degree[v]` for every vertex.
   - Enqueue all vertices with `in_degree == 0`.
   - Repeatedly dequeue $u$, add $u$ to output, decrement `in_degree[v]` for each neighbor $v$, and enqueue $v$ if `in_degree[v] == 0`.
   - *Cycle check:* If fewer than $|V|$ vertices are output, the graph contains a cycle.

---

### 3. GATE-Level Depth

#### Edge Classification Rules (Timestamps & Colors) when exploring $(u, v)$
| Edge Type | Relationship in DFS Forest | Color of $v$ when $(u, v)$ explored | Timestamp Condition |
| :--- | :--- | :--- | :--- |
| **Tree Edge** | $v$ first discovered from $u$ | **WHITE** | $d[u] < d[v] < f[v] < f[u]$ |
| **Back Edge** | $v$ is an ancestor of $u$ (or $u = v$) | **GRAY** | $d[v] \le d[u] < f[u] \le f[v]$ |
| **Forward Edge** | $v$ is a proper descendant of $u$ (non-tree) | **BLACK** | $d[u] < d[v] < f[v] < f[u]$ |
| **Cross Edge** | $v$ is neither ancestor nor descendant | **BLACK** | $d[v] < f[v] < d[u] < f[u]$ |

#### Parenthesis Theorem
For any two vertices $u$ and $v$, their discovery-finish intervals $[d[u], f[u]]$ and $[d[v], f[v]]$ satisfy exactly one of:
1. Completely disjoint: no ancestor-descendant relation.
2. $[d[u], f[u]] \subset [d[v], f[v]]$: $u$ is a descendant of $v$.
3. $[d[v], f[v]] \subset [d[u], f[u]]$: $v$ is a descendant of $u$.
They **never** partially overlap! Also, for $n = |V|$ vertices, timestamps occupy $1$ through $2|V|$.

#### Undirected vs. Directed Graphs (Critical Theorem)
- **Undirected Graph:** Every edge in a DFS is **only a Tree Edge or a Back Edge**. **No Forward Edges and no Cross Edges can exist.**
  - *Why?* If edge $\{u, v\}$ exists and $u$ is discovered before $v$, then $v$ must be discovered before $u$ finishes (either directly via $\{u,v\}$ as a tree edge, or via another path while $u$ is still GRAY, making $\{v, u\}$ a back edge). Thus $\{u,v\}$ can never connect two disjoint branches.
- **Directed Graph:** All 4 edge types (Tree, Back, Forward, Cross) can exist.

#### Cycle Detection
- **Directed graph has a cycle $\iff$ DFS yields at least one Back Edge.**
- **Undirected graph has a cycle $\iff$ DFS finds a visited neighbor $v \ne \text{parent}[u]$** (a Back Edge).

#### Time & Space Complexity
- **DFS (and Topological Sort via DFS or Kahn's):**
  - Adjacency List: **$O(V + E)$**
  - Adjacency Matrix: **$O(V^2)$**
  - Auxiliary Space: **$O(V)$** (colors, timestamps, recursion stack).

#### Connections to Other GATE Subjects
- **Compiler Design:** Loops in a Control Flow Graph (CFG) are identified via **back edges**.
- **Operating Systems:** Deadlock detection in Resource Allocation Graphs reduces to cycle detection in directed graphs.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2018 (MCQ, 1 Mark)
**Concept Tested:** Undirected DFS edge types (no cross edges) vs. undirected BFS level differences.

**Question:**
Let $G$ be a simple undirected graph. Let $T_D$ be a depth first search tree of $G$. Let $T_B$ be a breadth first search tree of $G$. Consider the following statements:
- **(I)** No edge of $G$ is a cross edge with respect to $T_D$. *(A cross edge in $G$ is between two nodes neither of which is an ancestor of the other in $T_D$.)*
- **(II)** For every edge $(u, v)$ of $G$, if $u$ is at depth $i$ and $v$ is at depth $j$ in $T_B$, then $|i - j| = 1$.

Which of the statements above must necessarily be true?
(A) I only $\quad$ (B) II only $\quad$ (C) Both I and II $\quad$ (D) Neither I nor II

**Step-by-Step Solution:**
1. **Check Statement (I):**
   - In a simple undirected graph $G$, DFS can produce **only tree edges and back edges**.
   - Every edge $(u, v)$ connects an ancestor and a descendant in $T_D$, so **no cross edge can exist**. Thus **(I) is TRUE**.
2. **Check Statement (II):**
   - Take a triangle graph on $3$ vertices $\{s, u, v\}$. Start BFS at $s$.
   - $s$ is at depth $0$; both $u$ and $v$ are at depth $1$.
   - Edge $(u, v)$ has depths $i = 1, j = 1$, giving $|i - j| = |1 - 1| = 0 \ne 1$.
   - (Remember from Subtopic 1: BFS guarantees $|i - j| \le 1$, *not* $|i - j| = 1$!)
   - Thus **(II) is FALSE**.

**Answer:** **(A) I only**

---

#### PYQ 2 — GATE CSE 2016, Set 1 (NAT, 1 Mark)
**Concept Tested:** Counting valid topological orderings of a DAG.

**Question:**
Consider a DAG with $6$ vertices $\{a, b, c, d, e, f\}$ having directed edges: $a \to b$, $a \to d$, $b \to c$, $d \to e$, $c \to f$, $e \to f$. Find the number of different topological orderings of the vertices of the graph.

**Step-by-Step Solution:**
1. **Fix vertices forced to the ends:**
   - $a$ has in-degree $0$ and every other vertex is reachable from $a$ $\implies a$ **must come 1st**.
   - $f$ has out-degree $0$ and depends on all other vertices $\implies f$ **must come 6th (last)**.
2. **Analyze the remaining $4$ positions (positions 2, 3, 4, 5) for $\{b, c, d, e\}$:**
   - Edge $b \to c$ forces **$b$ before $c$**.
   - Edge $d \to e$ forces **$d$ before $e$**.
   - There are **no** edges between $\{b, c\}$ and $\{d, e\}$.
3. **Count valid interleavings:**
   - Choose any $2$ of the $4$ middle slots for $\{b, c\}$; the earlier slot must be $b$ and the later slot must be $c$ ($1$ way).
   - The remaining $2$ slots must hold $d$ (earlier) and $e$ (later) ($1$ way).
   - Number of ways:
     $$\binom{4}{2} = \frac{4!}{2! \cdot 2!} = \frac{24}{4} = \mathbf{6}$$
   *(Specifically: `abcdef, abdcef, abdecf, adbcef, adbecf, adebcf`.)*

**Answer:** **6**

---

### 5. Common Mistakes & Traps
1. **Trap: Thinking an undirected graph can have Cross or Forward edges in DFS.**
   - Only **directed** graphs can have forward and cross edges in DFS. Undirected DFS only has tree and back edges.
2. **Trap: Checking `visited[v]` alone to detect a cycle in a directed graph.**
   - In a **directed** graph, visiting an already-visited **BLACK** vertex (Forward or Cross edge) is **NOT** a cycle! A cycle exists iff $v$ is **GRAY** (currently on the recursion stack $\rightarrow$ Back edge).
3. **Trap: Thinking Topological Sort is unique.**
   - A DAG can have many valid topological orderings (it is unique **if and only if** the DAG has a Hamiltonian path, i.e., a directed path touching all vertices).
4. **Trap: Assuming topological sort runs in increasing order of DFS finish time.**
   - It is **decreasing** (reverse) order of finish time $f[u]$, because a prerequisite $u$ finishes *after* all nodes $v$ reachable from it!

---

### 6. Revision Notes (Subtopic 2 — DFS & Topological Sort)
- **Data structure:** LIFO / recursion stack; **Time:** $O(V + E)$ (Adj List), $O(V^2)$ (Adj Matrix); **Space:** $O(V)$.
- **Timestamps:** $1 \le d[u] < f[u] \le 2|V|$; intervals $[d[u], f[u]]$ are nested or disjoint (**Parenthesis Theorem**).
- **Undirected DFS edges:** Only **Tree** and **Back** edges (no Forward, no Cross).
- **Directed DFS edges:**
  - **Tree / Forward:** $v$ is descendant ($d[u] < d[v] < f[v] < f[u]$).
  - **Back ($v$ GRAY):** $v$ is ancestor ($d[v] \le d[u] < f[u] \le f[v]$) $\iff$ **Cycle exists**.
  - **Cross ($v$ BLACK):** $d[v] < f[v] < d[u] < f[u]$.
- **Topological Sort:** Exists $\iff$ graph is a **DAG**.
  - **DFS method:** Decreasing order of finish time $f[\cdot]$.
  - **Kahn's method:** Repeatedly pick `in_degree == 0` vertices.
- **Must understand thoroughly before moving on:**
  - Why undirected DFS never produces cross or forward edges.
  - Why directed cycle detection needs a GRAY (recursion stack) check, not just `visited`.
  - Why decreasing DFS finish time produces a valid topological ordering.


---

## Subtopic 3: Minimum Spanning Trees — Kruskal's & Prim's Algorithms

### 1. Subtopic Importance
- **GATE CSE Importance:** Very high. Tested consistently via Cut/Cycle properties, MST uniqueness, weight transformations, dynamic edge insertion, and Kruskal/Prim execution traces.
- **Frequently Tested Concepts:**
  - Safe-edge Cut Property and Cycle Property.
  - Kruskal's vs. Prim's time complexities across sparse and dense graphs.
  - Effect of adding/scaling constants on edge weights (MST vs. Shortest Path contrast).
  - Uniqueness conditions for an MST.
- **Prerequisites:** Connected undirected graphs, tree property ($|V|-1$ edges), Greedy Choice Property, Binary Min-Heaps, and Disjoint Set Union (Union-Find).

---

### 2. Conceptual Teaching

#### What is a Minimum Spanning Tree (MST)?
Given a connected, undirected, weighted graph $G = (V, E)$:
- A **Spanning Tree** $T$ is a subset of edges that:
  1. Connects **all** $|V|$ vertices, and
  2. Contains **no cycles** (hence has **exactly $|V| - 1$ edges**).
- A **Minimum Spanning Tree (MST)** is a spanning tree whose total edge weight $\sum_{e \in T} w(e)$ is **minimum** possible.

#### Real-World Analogy
You want to lay underground fiber cables connecting $N$ towns so every town can reach every other town, while spending the minimum total money on cable. You don't need redundant loops—just a cheapest tree connecting everyone.

#### Why Greedy Works: The Cut Property (With Proof)
Partition $V$ into any two non-empty sets $(S, V \setminus S)$ — this is called a **Cut**. An edge *crosses* the cut if one endpoint is in $S$ and the other is in $V \setminus S$.

- **Cut Property:** Any edge $e = (u, v)$ of **minimum weight** crossing a cut $(S, V \setminus S)$ is guaranteed to belong to **at least one** MST.
- **Step-by-step Exchange Proof:**
  1. Let $T$ be any MST. If $e \in T$, we are done.
  2. Suppose $e \notin T$. Since $T$ is a spanning tree, there is a unique path in $T$ between $u \in S$ and $v \in V \setminus S$.
  3. Because $u$ and $v$ lie on opposite sides of the cut, that path must cross the cut at least once via some edge $e' \in T$.
  4. Since $e$ is a minimum-weight crossing edge, $w(e) \le w(e')$.
  5. Swap $e'$ out and $e$ in: $T' = (T \setminus \{e'\}) \cup \{e\}$.
  6. $T'$ is still a spanning tree, and its weight is $w(T') = w(T) - w(e') + w(e) \le w(T)$. Since $T$ is optimal, $T'$ must also be an MST!

#### Algorithm 1: Kruskal's Algorithm (Edge-by-Edge, Forest Merging)
1. Sort all edges in non-decreasing order of weight.
2. Start with $T = \emptyset$ (each vertex is its own 1-node component).
3. Scan sorted edges $(u, v)$ from smallest to largest:
   - Using Disjoint Set Union (`Find`), check if $u$ and $v$ are in **different** components.
   - If different: add $(u, v)$ to $T$ and merge (`Union(u, v)`).
   - If same: adding $(u, v)$ would form a cycle $\rightarrow$ **skip**.
4. Stop once $|T| = |V| - 1$.

*Why it satisfies the Cut Property:* When $(u, v)$ connects component $C_u$ to another component, it is the lightest edge crossing the cut $(C_u, V \setminus C_u)$, because all lighter edges have already been inspected.

#### Algorithm 2: Prim's Algorithm (Vertex-by-Vertex, Growing One Tree)
1. Pick any start vertex $r$. Set `key[r] = 0` and `key[v] = \infty` for all $v \ne r$.
2. Maintain set $S$ of vertices already in the MST (initially empty) and a Min-Priority Queue on `key[]`.
3. While priority queue is non-empty:
   - Extract vertex $u \notin S$ with **minimum `key[u]`**, add $u$ (and edge `(parent[u], u)`) to $T$, and add $u$ to $S$.
   - For each neighbor $v \notin S$ of $u$: if $w(u, v) < \text{key}[v]$, set `key[v] = w(u, v)` and `parent[v] = u`.

*Why it satisfies the Cut Property:* At every extraction, `(parent[u], u)` is the lightest edge crossing the cut $(S, V \setminus S)$.

#### Step-by-Step Numerical Trace on the Same Graph
Consider undirected graph on $\{A, B, C, D, E\}$ with edges:
$(A,B)=2,\; (A,C)=3,\; (B,C)=1,\; (B,D)=4,\; (C,D)=5,\; (C,E)=6,\; (D,E)=2$.

**Trace 1 — Kruskal's Algorithm:**
- Sorted edges: `(B,C):1`, `(A,B):2`, `(D,E):2`, `(A,C):3`, `(B,D):4`, `(C,D):5`, `(C,E):6`.
1. `(B,C):1` $\rightarrow$ Add! Components: `{A}, {B,C}, {D}, {E}`.
2. `(A,B):2` $\rightarrow$ Add! Components: `{A,B,C}, {D}, {E}`.
3. `(D,E):2` $\rightarrow$ Add! Components: `{A,B,C}, {D,E}`.
4. `(A,C):3` $\rightarrow$ `A` and `C` both in `{A,B,C}` (cycle!) $\rightarrow$ **Skip**.
5. `(B,D):4` $\rightarrow$ Add! Components: `{A,B,C,D,E}`. Now $4 = |V|-1$ edges $\rightarrow$ **Stop**.
- **MST Weight:** $1 + 2 + 2 + 4 = \mathbf{9}$.

**Trace 2 — Prim's Algorithm starting at `A`:**
- Init: `key[A]=0`, others $\infty$.
1. Extract `A` (`0`). Update neighbors: `key[B]=2 (p=A)`, `key[C]=3 (p=A)`.
2. Extract `B` (`2`, edge `(A,B)`). Update neighbors: `C` ($1 < 3 \implies$ `key[C]=1, p=B`), `D` (`key[D]=4, p=B`).
3. Extract `C` (`1`, edge `(B,C)`). Update neighbors: `D` ($5 \not< 4$, keep `4`), `E` (`key[E]=6, p=C`).
4. Extract `D` (`4`, edge `(B,D)`). Update neighbor: `E` ($2 < 6 \implies$ `key[E]=2, p=D`).
5. Extract `E` (`2`, edge `(D,E)`). Queue empty $\rightarrow$ **Stop**.
- Edges selected: `(A,B):2, (B,C):1, (B,D):4, (D,E):2` $\rightarrow$ **MST Weight:** $\mathbf{9}$.

---

### 3. GATE-Level Depth

#### Time & Space Complexities
| Algorithm | Implementation | Time Complexity | Best For |
| :--- | :--- | :--- | :--- |
| **Kruskal's** | Comparison sort + Union-Find (rank + path compression) | **$O(E \log E) = O(E \log V)$** | **Sparse** graphs ($E \ll V^2$) |
| **Prim's** | Binary Min-Heap + Adj List | **$O((V+E) \log V) = O(E \log V)$** | General / Sparse graphs |
| **Prim's** | Unsorted Array + Adj Matrix | **$O(V^2)$** | **Dense** graphs ($E = \Theta(V^2)$) |
| **Prim's** | Fibonacci Heap + Adj List | **$O(E + V \log V)$** | Asymptotically fastest on dense graphs |

*(Note: For simple connected graphs, $V - 1 \le E \le \frac{V(V-1)}{2}$, so $\log E = \Theta(\log V)$.)*

#### Key MST Properties Tested in GATE
1. **Cycle Property:** In any cycle $C$ of $G$, an edge of **strictly maximum** weight in $C$ can **never** be in any MST.
2. **Uniqueness of MST:**
   - If all edge weights are **distinct**, the MST is **unique**.
   - *Important converse check:* A graph with **repeated** edge weights *can still* have a unique MST (for instance, if the repeated weight only occurs on edges not tied at any cut, or if the graph itself is already a tree!). So distinct weights are **sufficient, not necessary** for uniqueness.
3. **Negative Weights:** Both Prim's and Kruskal's work correctly even when edges have **negative** or **zero** weights (unlike Dijkstra!).
4. **Weight Transformations:**
   - Adding a constant $c$ to every edge changes every spanning tree's total weight by $(|V|-1)c$, so the relative ordering of spanning trees is unchanged $\implies$ **the MST edges remain the exact same**!
   - Multiplying every edge by $k > 0$ also keeps the **MST edges unchanged**.
   - *(Contrast with Shortest Paths: adding $+c$ to all edges can change shortest paths because different paths have different numbers of edges!)*

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2007 (MCQ, 2 Marks)
**Concept Tested:** Cut/Cycle properties and uniqueness when multiple minimum-weight edges may exist.

**Question:**
Let $w$ be the minimum weight among all edge weights in an undirected connected graph. Let $e$ be a specific edge of weight $w$. Which of the following is FALSE?
(A) There is a minimum spanning tree containing $e$.
(B) If $e$ is not in a minimum spanning tree $T$, then in the cycle formed by adding $e$ to $T$, all edges have the same weight.
(C) Every minimum spanning tree has an edge of weight $w$.
(D) $e$ is present in every minimum spanning tree.

**Step-by-Step Solution:**
1. **(A) TRUE:** Consider the cut separating one endpoint of $e$ from the rest (or Kruskal's sorting $e$ first). Because $w$ is the global minimum weight, $e$ is a minimum-weight edge crossing its cut, so by the Cut Property there is at least one MST containing $e$.
2. **(B) TRUE:** Suppose $e \notin T$ for an MST $T$. Adding $e$ to $T$ creates a unique cycle $C$. Every edge $e' \in C$ has weight $w(e') \ge w$ (since $w$ is the global minimum). Could any $e' \in C$ have $w(e') > w$? No! Because then replacing $e'$ with $e$ would give a spanning tree of strictly smaller weight, contradicting that $T$ is an MST. Hence every edge on $C$ has weight $w$.
3. **(C) TRUE:** Every MST has the same minimum total weight. From (B), if an MST doesn't contain $e$, the cycle formed by adding $e$ consists entirely of weight-$w$ edges, so that MST still contains edges of weight $w$.
4. **(D) FALSE:** Take a triangle with all 3 edges having weight $w = 1$. Every spanning tree picks 2 of the 3 edges, so there are 3 MSTs, and a specific edge $e$ is missing from one of them!

**Answer:** **(D)**

---

#### PYQ 2 — GATE CSE 2020 (MCQ, 2 Marks)
**Concept Tested:** Cycle property & maintaining an MST under dynamic edge insertion.

**Question:**
Let $G = (V, E)$ be a weighted undirected graph and let $T$ be a Minimum Spanning Tree (MST) of $G$ maintained using adjacency lists. Suppose a new weighted edge $(u, v) \in V \times V$ is added to $G$. The worst-case time complexity of determining if $T$ is still an MST of the resultant graph is:
(A) $\Theta(|E| + |V|)$ $\quad$ (B) $\Theta(|E||V|)$ $\quad$ (C) $\Theta(|E|\log|V|)$ $\quad$ (D) $\Theta(|V|)$

**Step-by-Step Solution:**
1. Adding edge $e = (u, v)$ to spanning tree $T$ creates a **unique cycle** consisting of $(u, v)$ plus the unique path $P_{u,v}$ between $u$ and $v$ inside $T$.
2. By the **Cycle Property**, $T$ remains an MST if and only if $w(u, v) \ge w_{\max}$, where $w_{\max}$ is the maximum edge weight along path $P_{u,v}$ in $T$. (If $w(u, v) < w_{\max}$, swapping out the $w_{\max}$ edge for $(u, v)$ produces a lighter spanning tree.)
3. To find $P_{u,v}$ and $w_{\max}$, we only need to run BFS or DFS on the **tree $T$** (not the whole graph $G$!) starting from $u$ until we reach $v$.
4. Since $T$ is a tree stored in adjacency lists, $T$ has $|V|$ vertices and $|V| - 1$ edges. Traversing $T$ takes time:
   $$\Theta(|V| + |E_T|) = \Theta(|V| + (|V| - 1)) = \mathbf{\Theta(|V|)}$$

**Answer:** **(D) $\Theta(|V|)$**

---

### 5. Common Mistakes & Traps
1. **Trap: Thinking Prim's or Kruskal's fail on negative edge weights.**
   - False! Only Dijkstra's shortest-path algorithm assumes non-negative weights. MST algorithms work cleanly with negative weights.
2. **Trap: Thinking "Distinct weights $\iff$ Unique MST".**
   - Distinct weights guarantees a unique MST ($\implies$), **not** the reverse ($\not\Leftarrow$). A graph with duplicate weights can still have a unique MST.
3. **Trap: Confusing MST invariance with Shortest-Path invariance under $+c$.**
   - Adding $+c$ to every edge never changes the MST, whereas it *can* change shortest paths (a path with fewer edges gains less total $+c$).
4. **Trap: Picking $\Theta(|E| + |V|)$ in GATE 2020 style dynamic MST questions.**
   - You do *not* inspect all $|E|$ edges of $G$ — you only search inside the MST $T$, which has $|V|-1$ edges!

---

### 6. Revision Notes (Subtopic 3 — MST)
- **Spanning Tree:** Connected, acyclic subgraph covering all $|V|$ vertices ($|V|-1$ edges).
- **Cut Property:** Minimum-weight edge across any cut $(S, V \setminus S)$ is in at least one MST.
- **Cycle Property:** Strictly heaviest edge in any cycle is in **no** MST.
- **Kruskal's:** Sort edges + Union-Find $\rightarrow$ **$O(E \log E) = O(E \log V)$** (great for sparse graphs).
- **Prim's:** Priority Queue growing 1 tree $\rightarrow$ **$O(E \log V)$** (Binary Heap), **$O(E + V \log V)$** (Fibonacci Heap), **$O(V^2)$** (Array + Adj Matrix, best for dense graphs).
- **Distinct weights $\implies$ Unique MST** (converse false).
- **Adding $+c$ or multiplying by $k > 0$** preserves the MST.
- **Must understand thoroughly before moving on:**
  - Exchange argument proof of the Cut Property.
  - Why Prim's array version beats Binary Heap on dense graphs ($E = \Theta(V^2)$).
  - Why checking if $T$ remains an MST after adding one edge takes $\Theta(|V|)$ time.

---

## Subtopic 4: Single-Source Shortest Paths — Dijkstra's & Bellman-Ford

### 1. Subtopic Importance
- **GATE CSE Importance:** Very high. Tested both in **Algorithms** (complexities, negative edge failures, relaxation passes, reweighting) and in **Computer Networks** (OSPF uses Dijkstra; RIP/Distance Vector uses Bellman-Ford).
- **Frequently Tested Concepts:**
  - Why Dijkstra requires non-negative edge weights ($w(e) \ge 0$).
  - Why Bellman-Ford runs $|V| - 1$ relaxation passes and uses a $|V|$-th pass to detect negative cycles.
  - Priority-queue complexities of Dijkstra ($O((V+E)\log V)$ vs $O(E + V\log V)$ vs $O(V^2)$).
  - Effect of adding constants vs potential-function reweighting on shortest paths.
- **Prerequisites:** Greedy algorithms, Dynamic Programming, BFS (unweighted shortest path), and Binary Min-Heaps.

---

### 2. Conceptual Teaching

#### What is the Single-Source Shortest Path (SSSP) Problem?
Given a weighted graph $G = (V, E)$ and a source vertex $s$, find the minimum-weight path from $s$ to **every** vertex $v \in V$.

#### Core Mechanism: Edge Relaxation
We maintain `dist[v]` = best known distance from $s$ to $v$ (`dist[s] = 0`, and `dist[v] = \infty` initially for $v \ne s$).
**Relaxing** a directed edge $(u, v)$ with weight $w(u, v)$ means checking whether going through $u$ gives a strictly shorter path to $v$:
$$\text{if } \text{dist}[u] + w(u, v) < \text{dist}[v] \implies \text{dist}[v] = \text{dist}[u] + w(u, v), \quad \text{parent}[v] = u$$

#### Algorithm 1: Dijkstra's Algorithm (Greedy — Non-Negative Weights Only!)
1. Initialize `dist[s] = 0`, others $\infty$; put all vertices into a Min-Priority Queue keyed by `dist[]`.
2. Repeat while the queue is non-empty:
   - Extract vertex $u$ with **minimum `dist[u]`** and mark $u$ as finalized ($S \leftarrow S \cup \{u\}$).
   - Relax all outgoing edges $(u, v)$ of $u$.

**Why Dijkstra works when all $w(e) \ge 0$:**
When $u$ is extracted with the smallest `dist[u]` among all unfinalized vertices, any alternative path to $u$ must first leave the finalized set $S$ through some other unfinalized vertex $x$ (which already has $\text{dist}[x] \ge \text{dist}[u]$). Because every remaining edge has weight $\ge 0$, extending from $x$ to $u$ can never produce a total weight smaller than $\text{dist}[u]$. Hence finalizing $u$ is safe!

**Why Dijkstra FAILS with Negative Edge Weights (Counterexample):**
Consider $3$ vertices $\{S, A, B\}$ with edges $S \to A$ ($5$), $S \to B$ ($2$), and $A \to B$ ($-10$).
1. Extract $S(0)$: `dist[B] = 2`, `dist[A] = 5`.
2. Minimum in queue is $B(2)$ $\rightarrow$ Dijkstra **finalizes** $B$ with `dist[B] = 2`!
3. Extract $A(5)$, relax $A \to B$: $5 + (-10) = -5 < 2$. True shortest distance to $B$ is **$-5$**, not $2$! Because $B$ was already finalized (and if $B$ had outgoing edges, they were already propagated using the wrong value `2`), Dijkstra fails.

#### Algorithm 2: Bellman-Ford Algorithm (Dynamic Programming — Handles Negative Edges)
Any simple shortest path in a graph of $|V|$ vertices has **at most $|V| - 1$ edges** (visiting each vertex at most once).
1. Initialize `dist[s] = 0`, all other `dist[v] = \infty`.
2. **Repeat $|V| - 1$ times (passes):**
   - Relax **every** edge $(u, v) \in E$.
   - *Why $|V|-1$ passes?* By induction, after pass $k$, `dist[v]` is at most the shortest path weight from $s$ to $v$ using $\le k$ edges. After $|V|-1$ passes, all simple shortest paths are guaranteed to be found!
3. **Negative-Weight Cycle Check ($|V|$-th pass):**
   - Scan all $|E|$ edges one more time.
   - If **any** edge $(u, v)$ satisfies $\text{dist}[u] + w(u, v) < \text{dist}[v]$, then a **negative-weight cycle reachable from $s$** exists (shortest paths are $-\infty$ / undefined).

#### Step-by-Step Numerical Trace (Bellman-Ford)
Directed graph on $\{S, A, B, C\}$ with edges processed in order:
$(S,A):4,\; (S,B):5,\; (B,A):-3,\; (A,C):2,\; (B,C):6$.
Here $|V| = 4 \implies 3$ relaxation passes + $1$ cycle-check pass:
- **Init:** `S=0, A=∞, B=∞, C=∞`
- **Pass 1:**
  - `(S,A):4` $\rightarrow$ `A = 4`
  - `(S,B):5` $\rightarrow$ `B = 5`
  - `(B,A):-3` $\rightarrow 5 + (-3) = 2 < 4 \implies$ `A = 2`
  - `(A,C):2` $\rightarrow 2 + 2 = 4 < \infty \implies$ `C = 4`
  - `(B,C):6` $\rightarrow 5 + 6 = 11 \not< 4$ (no change)
- **Pass 2:** Check all 5 edges $\rightarrow$ no distance decreases!
- **Pass 3 & Pass 4 (check pass):** No distance decreases $\implies$ No negative cycle.
- **Final Shortest Distances from $S$:** `S=0, A=2, B=5, C=4`.

---

### 3. GATE-Level Depth

#### Time & Space Complexities Comparison
| Algorithm | Conditions | Time Complexity | Space |
| :--- | :--- | :--- | :--- |
| **Dijkstra (Array + Adj Matrix)** | $w(e) \ge 0$ | **$O(V^2)$** | $O(V)$ |
| **Dijkstra (Binary Heap + Adj List)** | $w(e) \ge 0$ | **$O((V + E) \log V)$** | $O(V)$ |
| **Dijkstra (Fibonacci Heap + Adj List)** | $w(e) \ge 0$ | **$O(E + V \log V)$** | $O(V)$ |
| **Bellman-Ford** | Negative edges allowed; detects reachable negative cycles | **$O(V \cdot E)$** | $O(V)$ |
| **DAG Shortest Path (Topological Sort + 1 pass)** | Directed Acyclic Graph (negative edges allowed) | **$O(V + E)$** | $O(V)$ |

#### Critical Edge Cases & Subtle Rules
1. **Adding $+c$ to every edge weight:**
   - Unlike MST, adding a constant $c$ to every edge **can change shortest paths**!
   - *Example:* Path $P_1$: $S \to A$ (1 edge, weight $5$). Path $P_2$: $S \to B \to A$ (2 edges, weights $2 + 2 = 4$). Shortest path is $P_2$. Now add $+3$ to every edge: $P_1$ becomes $8$, while $P_2$ becomes $5 + 5 = 10$. Now $P_1$ is shorter!
2. **Potential Reweighting ($w'(u,v) = w(u,v) + f(u) - f(v)$):**
   - For any path $P = v_0 \to v_1 \to \dots \to v_k$ from $v_0$ to $v_k$:
     $$w'(P) = \sum_{i=1}^{k}\big(w(v_{i-1}, v_i) + f(v_{i-1}) - f(v_i)\big) = w(P) + f(v_0) - f(v_k)$$
   - Every intermediate term telescopes and cancels! Since every path from $v_0$ to $v_k$ shifts by the exact same constant $f(v_0) - f(v_k)$, shortest paths are **always preserved for every function $f$**.
3. **Unreachable Negative Cycles:**
   - Bellman-Ford starting at $s$ only detects negative cycles **reachable from $s$** (vertices unreachable from $s$ remain at $\text{dist} = \infty$, so $\infty + w$ never relaxes).

#### Connections to Other GATE Subjects
- **Computer Networks:**
  - **OSPF** (Link-State routing) runs **Dijkstra's** algorithm.
  - **RIP** (Distance-Vector routing) is based on **Bellman-Ford**.

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2005 (MCQ, 2 Marks)
**Concept Tested:** Time complexity of Dijkstra's algorithm with a Binary Heap.

**Question:**
Let $G(V, E)$ be an undirected graph with positive edge weights. Dijkstra's single source shortest path algorithm can be implemented using the binary heap data structure with time complexity:
(A) $O(|V|^2)$ $\quad$ (B) $O(|E| + |V|\log|V|)$ $\quad$ (C) $O(|V|\log|V|)$ $\quad$ (D) $O((|E| + |V|)\log|V|)$

**Step-by-Step Solution:**
1. Building the binary heap takes $O(|V|)$.
2. The `Extract-Min` operation is called once per vertex ($|V|$ times), each taking $O(\log |V|)$ $\implies O(|V| \log |V|)$.
3. Each edge $(u, v)$ triggers at most one `Decrease-Key` operation in the binary heap (twice in an undirected graph), and each `Decrease-Key` takes $O(\log |V|)$ $\implies O(|E| \log |V|)$.
4. Total worst-case time:
   $$O(|V| + |V|\log|V| + |E|\log|V|) = \mathbf{O((|E| + |V|)\log|V|)}$$
   *(Note: Option (B) $O(|E| + |V|\log|V|)$ is for a **Fibonacci Heap**, not a Binary Heap!)*

**Answer:** **(D) $O((|E| + |V|)\log|V|)$**

---

#### PYQ 2 — GATE CSE 2020 (MCQ, 2 Marks)
**Concept Tested:** Path-length telescoping under potential reweighting $w'(u,v) = w(u,v) + f(u) - f(v)$.

**Question:**
Let $G = (V, E)$ be a directed, weighted graph with weight function $w: E \to \mathbb{R}$. For some function $f: V \to \mathbb{R}$, for each edge $(u, v) \in E$, define $w'(u, v)$ as $w(u, v) + f(u) - f(v)$. Which one of the options completes the following sentence so that it is TRUE?
*"The shortest paths in $G$ under $w$ are shortest paths under $w'$ too, _______."*
(A) for every $f: V \to \mathbb{R}$
(B) if and only if $\forall u \in V$, $f(u)$ is positive
(C) if and only if $\forall u \in V$, $f(u)$ is negative
(D) if and only if $f(u)$ is the distance from $s$ to $u$ in the graph obtained by adding a new vertex $s$ to $G$ and edges of zero weight from $s$ to every vertex of $G$

**Step-by-Step Solution:**
1. Let $P = \langle v_0, v_1, \dots, v_k \rangle$ be *any* path from $v_0$ to $v_k$ in $G$.
2. Sum the modified weights along $P$:
   $$w'(P) = \sum_{i=1}^{k} \big(w(v_{i-1}, v_i) + f(v_{i-1}) - f(v_i)\big)$$
   $$w'(P) = \sum_{i=1}^{k} w(v_{i-1}, v_i) + \big(f(v_0) - f(v_1) + f(v_1) - f(v_2) + \dots + f(v_{k-1}) - f(v_k)\big)$$
   $$w'(P) = w(P) + f(v_0) - f(v_k)$$
3. Notice that $f(v_0) - f(v_k)$ depends **only on the start and end vertices**, not on intermediate vertices or path length!
4. Therefore, for any two paths $P_1, P_2$ from $v_0$ to $v_k$:
   $$w(P_1) \le w(P_2) \iff w'(P_1) \le w'(P_2)$$
   regardless of what $f: V \to \mathbb{R}$ is! *(Option (D) describes Johnson's specific choice of $f$ to make $w' \ge 0$ so Dijkstra can run, NOT the condition for preserving shortest paths.)*

**Answer:** **(A) for every $f: V \to \mathbb{R}$**

---

### 5. Common Mistakes & Traps
1. **Trap: Thinking Dijkstra works if there are no negative *cycles*, even with negative *edges*.**
   - Wrong! Even a **single negative edge** with no cycles can make Dijkstra fail (as shown in our 3-vertex counterexample). Dijkstra needs *all* edge weights $\ge 0$.
2. **Trap: Confusing Binary Heap vs. Fibonacci Heap complexity for Dijkstra.**
   - Binary Heap = $O((V + E)\log V)$; Fibonacci Heap = $O(E + V\log V)$.
3. **Trap: Thinking adding $+c$ to all edges preserves shortest paths (like MST).**
   - Adding $+c$ penalizes paths with *more edges* more heavily, so shortest paths can change!
4. **Trap: Picking Option (D) in the GATE 2020 reweighting question.**
   - Always check the telescoping sum algebraically rather than jumping at a familiar-sounding Johnson's algorithm description.

---

### 6. Revision Notes (Subtopic 4 — Dijkstra & Bellman-Ford)
- **Relaxation:** `if dist[u] + w(u,v) < dist[v]: dist[v] = dist[u] + w(u,v)`.
- **Dijkstra (Greedy):**
  - Requires **$w(e) \ge 0$**.
  - Time: **$O(V^2)$** (array), **$O((V+E)\log V)$** (Binary Heap), **$O(E + V\log V)$** (Fibonacci Heap).
- **Bellman-Ford (DP):**
  - Allows **negative edges**; detects reachable **negative cycles** on the $|V|$-th pass.
  - Runs $|V| - 1$ passes of relaxing all $|E|$ edges $\implies$ **$O(VE)$** time, $O(V)$ space.
- **DAG Shortest Path:** Topological order + 1 pass $\implies$ **$O(V+E)$** (works with negative weights).
- **Potential reweighting** $w'(u,v) = w(u,v) + f(u) - f(v)$ preserves shortest paths for **all** $f$.
- **Must understand thoroughly before moving on:**
  - Why Dijkstra fails on a negative edge even without a negative cycle.
  - Why Bellman-Ford needs $|V| - 1$ passes (and $|V|$-th pass for cycle detection).
  - Why potential reweighting telescopes and preserves shortest paths.

---

## Subtopic 5: All-Pairs Shortest Paths — Floyd-Warshall

### 1. Subtopic Importance
- **GATE CSE Importance:** Moderate-to-high. Tested for its **Dynamic Programming** formulation, $O(V^3)$ complexity, loop ordering (`k` outermost!), negative-cycle detection via diagonal entries, and comparison with running Dijkstra $|V|$ times.
- **Frequently Tested Concepts:**
  - Recognizing Floyd-Warshall as **Dynamic Programming** (not Greedy).
  - Deriving and tracing the DP recurrence $D^{(k)}[i][j]$.
  - Why `k` must be the outermost loop.
  - Detecting negative-weight cycles using $D[i][i] < 0$.
- **Prerequisites:** Dynamic Programming (optimal substructure & overlapping subproblems), adjacency matrices, and Bellman-Ford / Dijkstra (Subtopic 4).

---

### 2. Conceptual Teaching

#### What is the All-Pairs Shortest Path (APSP) Problem?
Instead of finding shortest paths from one single source $s$, we want a matrix $D$ where $D[i][j]$ is the shortest-path weight from **every vertex $i$** to **every vertex $j$** ($1 \le i, j \le |V|$).

#### Real-World Analogy
Think of the distance chart at the back of a highway atlas showing driving distances between **every pair** of cities (`Mumbai ↔ Delhi`, `Delhi ↔ Bengaluru`, `Mumbai ↔ Bengaluru`, etc.).

#### How Dynamic Programming Solves It (Step-by-Step Derivation)
Number the vertices $1, 2, \dots, V$.
Instead of restricting the *number of edges* (like Bellman-Ford), Floyd-Warshall restricts **which vertices are allowed as intermediate stops**!

Define the DP state:
$$D^{(k)}[i][j] = \text{weight of the shortest path from } i \text{ to } j \text{ using ONLY intermediate vertices from } \{1, 2, \dots, k\}$$

1. **Base Case ($k = 0$, no intermediate vertices allowed):**
   $$D^{(0)}[i][j] = \begin{cases} 0 & \text{if } i = j \\ w(i, j) & \text{if edge } (i, j) \in E \\ \infty & \text{otherwise} \end{cases}$$

2. **Transition ($k \ge 1$): When we allow vertex $k$ as an intermediate stop, there are only two possibilities for the optimal path from $i$ to $j$:**
   - **Case 1:** The shortest path does **not** use vertex $k$ as an intermediate vertex.
     Then all its intermediate vertices come from $\{1, \dots, k-1\}$, so its cost is $D^{(k-1)}[i][j]$.
   - **Case 2:** The shortest path **does** pass through vertex $k$ (assuming no negative cycles, it visits $k$ at most once).
     It splits into two subpaths: $i \leadsto k$ and $k \leadsto j$, each using only intermediate vertices in $\{1, \dots, k-1\}$. By optimal substructure, their costs are $D^{(k-1)}[i][k]$ and $D^{(k-1)}[k][j]$.
   - **Recurrence:**
     $$D^{(k)}[i][j] = \min\Big( D^{(k-1)}[i][j], \;\; D^{(k-1)}[i][k] + D^{(k-1)}[k][j] \Big)$$

#### Step-by-Step Numerical Trace
Consider a $3$-vertex directed graph $\{1, 2, 3\}$ with edges:
$1 \to 2 = 3$, $1 \to 3 = 8$, $2 \to 1 = 5$, $2 \to 3 = -4$, $3 \to 1 = 2$.

- **$D^{(0)}$ (Direct edges):**
  $$\begin{pmatrix} 0 & 3 & 8 \\ 5 & 0 & -4 \\ 2 & \infty & 0 \end{pmatrix}$$

- **Iteration $k = 1$ (allow vertex $1$ as intermediate):**
  - Check $D[3][2]$: $\min(\infty,\; D[3][1] + D[1][2]) = \min(\infty,\; 2 + 3) = \mathbf{5}$.
  - Other off-diagonal entries do not improve.
  $$D^{(1)} = \begin{pmatrix} 0 & 3 & 8 \\ 5 & 0 & -4 \\ 2 & 5 & 0 \end{pmatrix}$$

- **Iteration $k = 2$ (allow $\{1, 2\}$ as intermediates):**
  - Check $D[1][3]$: $\min(8,\; D[1][2] + D[2][3]) = \min(8,\; 3 + (-4)) = \mathbf{-1}$.
  - Other entries do not improve.
  $$D^{(2)} = \begin{pmatrix} 0 & 3 & -1 \\ 5 & 0 & -4 \\ 2 & 5 & 0 \end{pmatrix}$$

- **Iteration $k = 3$ (allow $\{1, 2, 3\}$ as intermediates):**
  - Check $D[2][1]$: $\min(5,\; D[2][3] + D[3][1]) = \min(5,\; -4 + 2) = \mathbf{-2}$.
  - Other entries do not improve.
  $$D^{(3)} = \begin{pmatrix} 0 & 3 & -1 \\ -2 & 0 & -4 \\ 2 & 5 & 0 \end{pmatrix}$$

Notice all diagonal entries remain $0$ ($\ge 0$), confirming **no negative-weight cycles**.

---

### 3. GATE-Level Depth

#### Why `k` MUST Be the Outermost Loop
```c
for (k = 1; k <= V; k++)
    for (i = 1; i <= V; i++)
        for (j = 1; j <= V; j++)
            D[i][j] = min(D[i][j], D[i][k] + D[k][j]);
```
- When updating $D[i][j]$ in phase $k$, we need $D^{(k-1)}[i][k]$ and $D^{(k-1)}[k][j]$ to already reflect all paths using $\{1, \dots, k-1\}$.
- Putting `k` inside (`i, j, k`) fails because $D[i][k]$ or $D[k][j]$ might still only hold direct edges when $(i, j)$ is evaluated!
- Also notice why in-place update on a single $V \times V$ matrix `D[i][j]` is valid (assuming no negative cycles): in iteration $k$, $D[i][k]$ and $D[k][j]$ cannot change via $k$ itself because $D[k][k] = 0$, so `D[i][k] = min(D[i][k], D[i][k] + 0)` and `D[k][j] = min(D[k][j], 0 + D[k][j])`.

#### Time & Space Complexity (and Dense vs. Sparse Comparison)
- **Floyd-Warshall:**
  - **Time:** **$O(V^3)$** (3 nested loops of size $V$).
  - **Space:** **$O(V^2)$** (in-place 2D matrix).
- **Comparing APSP Approaches:**
  - **Running Bellman-Ford $|V|$ times:** $O(V^2 E)$ — up to $O(V^4)$ on dense graphs!
  - **Running Dijkstra $|V|$ times (for $w \ge 0$):**
    - Binary Heap: $O(V(V + E)\log V)$
    - Fibonacci Heap: $O(V^2 \log V + VE)$
  - **Takeaway:** For **dense graphs** ($E = \Theta(V^2)$) or when **negative edges** exist, Floyd-Warshall ($O(V^3)$) is clean and fast. For **sparse non-negative graphs** ($E = O(V)$), $|V|$ runs of Dijkstra ($O(V^2 \log V)$) beats Floyd-Warshall!

#### Detecting Negative Cycles & Transitive Closure Connection
- **Negative Cycle Check:** After Floyd-Warshall finishes, if **any diagonal entry $D[i][i] < 0$**, then vertex $i$ lies on a negative-weight cycle! (Because there is a non-trivial path from $i$ back to $i$ of total negative weight.)
- **Transitive Closure (Warshall's Algorithm):** Replacing `+` with `AND` (`&&`) and `min` with `OR` (`||`) on a Boolean adjacency matrix computes reachability in $O(V^3)$ time:
  $$T^{(k)}[i][j] = T^{(k-1)}[i][j] \;\lor\; \big(T^{(k-1)}[i][k] \land T^{(k-1)}[k][j]\big)$$

---

### 4. Previous-Year Questions (PYQs)

#### PYQ 1 — GATE CSE 2016, Set 2 (MCQ, 1 Mark)
**Concept Tested:** Algorithmic design paradigm behind Floyd-Warshall.

**Question:**
The Floyd-Warshall algorithm for all-pair shortest paths computation is based on:
(A) Greedy paradigm
(B) Divide-and-Conquer paradigm
(C) Dynamic Programming paradigm
(D) neither Greedy nor Divide-and-Conquer nor Dynamic Programming paradigm

**Step-by-Step Solution:**
1. Floyd-Warshall breaks the problem into overlapping subproblems $D^{(k)}[i][j]$ parameterized by the allowed intermediate vertex set $\{1, \dots, k\}$.
2. It uses optimal substructure via $D^{(k)}[i][j] = \min\big(D^{(k-1)}[i][j],\; D^{(k-1)}[i][k] + D^{(k-1)}[k][j]\big)$ and tabulates solutions bottom-up.
3. Hence it is purely based on the **Dynamic Programming paradigm**.

**Answer:** **(C) Dynamic Programming paradigm**

---

### 5. Common Mistakes & Traps
1. **Trap: Putting `k` as the innermost loop (`for i ... for j ... for k`).**
   - Wrong! `k` **must be the outermost loop** so that all shortest paths using $\{1, \dots, k-1\}$ are finalized before vertex $k$ is used as an intermediate hub.
2. **Trap: Thinking Floyd-Warshall cannot handle negative edge weights.**
   - It **can** handle negative edge weights! It only fails to define finite shortest paths when a **negative-weight cycle** exists (which it detects via $D[i][i] < 0$).
3. **Trap: Thinking Floyd-Warshall is always better than running Dijkstra $V$ times.**
   - On sparse graphs ($E = O(V)$) with non-negative weights, $V$ runs of Dijkstra take $O(V^2 \log V)$, which is asymptotically faster than Floyd-Warshall's $O(V^3)$.
4. **Trap: Forgetting $\infty + (\text{negative weight})$ in hand traces.**
   - In implementation and hand tracing, $\infty + (-4)$ is still $\infty$ (unreachable), *not* smaller than another finite distance!

---

### 6. Revision Notes (Subtopic 5 — Floyd-Warshall & Complete Graph Algorithms Summary)
- **Floyd-Warshall Paradigm:** **Dynamic Programming**.
- **Recurrence:** $D^{(k)}[i][j] = \min\big(D^{(k-1)}[i][j],\; D^{(k-1)}[i][k] + D^{(k-1)}[k][j]\big)$ with `k` as the **outermost** loop.
- **Complexity:** **$O(V^3)$** time, **$O(V^2)$** space.
- **Negative edges:** Allowed; **Negative cycle** exists iff **$D[i][i] < 0$** for some $i$.

#### Master Comparison Table (All Graph Algorithms)
| Algorithm | Purpose | Paradigm | Handles Negative Edges? | Time Complexity (Standard) |
| :--- | :--- | :--- | :--- | :--- |
| **BFS** | Traversal / Unweighted SSSP | Queue (Level-order) | N/A (unweighted) | $O(V + E)$ (List), $O(V^2)$ (Matrix) |
| **DFS** | Traversal / Cycles / Topo Sort | Stack / Recursion | N/A | $O(V + E)$ (List), $O(V^2)$ (Matrix) |
| **Kruskal** | Minimum Spanning Tree | Greedy (Cut Property) | **Yes** | $O(E \log E) = O(E \log V)$ |
| **Prim** | Minimum Spanning Tree | Greedy (Cut Property) | **Yes** | $O(E \log V)$ (Heap), $O(V^2)$ (Matrix) |
| **Dijkstra** | Single-Source Shortest Path | Greedy | **No** ($w \ge 0$ only) | $O((V+E)\log V)$ (Bin Heap), $O(E + V\log V)$ (Fib) |
| **Bellman-Ford** | Single-Source Shortest Path | Dynamic Programming | **Yes** (detects neg. cycles) | $O(V \cdot E)$ |
| **Floyd-Warshall** | All-Pairs Shortest Path | Dynamic Programming | **Yes** (detects neg. cycles) | $O(V^3)$ |

- **Must understand thoroughly:**
  - Why `k` is the outermost loop in Floyd-Warshall.
  - Why $D[i][i] < 0$ signals a negative cycle.
  - When $V$ runs of Dijkstra beat Floyd-Warshall vs. when Floyd-Warshall wins.

