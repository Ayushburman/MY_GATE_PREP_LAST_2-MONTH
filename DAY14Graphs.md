<div align="center">

# 🕸️ Graph Theory & Graph Algorithms
### Complete GATE 2027 CSE Mastery Notes

![GATE](https://img.shields.io/badge/GATE-2027_CSE-blue?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-brightgreen?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Hinglish-orange?style=for-the-badge)

</div>

> [!IMPORTANT]
> **Goal:** Graphs ka koi bhi conceptual, numerical, MSQ, MCQ ya NAT question aaye, toh tum uska approach independently identify aur solve kar sako.

**Learning sequence:** Definition → Diagram → Formula → Example → Application → GATE question

**Legend:** 🔴 Must master · 🟣 Advanced · 🟢 Additional

## 📚 Contents
[Syllabus](#-0-syllabus-mapping) · [Fundamentals](#-part-1--graph-fundamentals) · [Trees](#-part-2--trees-and-spanning-trees) · [Representations](#-part-3--graph-representations) · [Traversals](#-part-4--graph-traversals) · [DAG](#-part-5--dag-and-topological-sorting) · [MST](#-part-6--minimum-spanning-tree) · [Shortest Paths](#-part-7--shortest-paths) · [Advanced](#-part-8--advanced-algorithms) · [Colouring](#-part-9--graph-colouring) · [Matching](#-part-10--matching) · [Euler & Hamiltonian](#-part-11--euler-and-hamiltonian-graphs) · [Isomorphism & Planarity](#-part-12--isomorphism-and-planarity) · [PYQs](#-part-13--gate-pyqs-solved) · [Cheat Sheet](#-part-14--formula-cheat-sheet) · [Traps](#-part-15--20-exam-traps)

---

## 🔵 0. Syllabus Mapping

| Section | Graph topics |
|---|---|
| Discrete Mathematics | Connectivity, Matching, Colouring |
| Programming & Data Structures | Graphs |
| Algorithms | Traversals, MST, Shortest Paths |

*Source: Official GATE 2027 CSE syllabus (IIT Madras).*

<details>
<summary><b>🗺️ Complete topic roadmap</b></summary>

| No. | Topic | Priority |
|--:|---|:--:|
| 1 | Fundamentals and terminology | 🔴 |
| 2 | Types of graphs | 🔴 |
| 3 | Degree, edges, formulas | 🔴 |
| 4 | Walk, trail, path, cycle | 🔴 |
| 5 | Connectedness and components | 🔴 |
| 6 | Trees and spanning trees | 🔴 |
| 7 | Representations | 🔴 |
| 8 | BFS | 🔴 |
| 9 | DFS | 🔴 |
| 10 | BFS vs DFS | 🔴 |
| 11 | Topological sorting and DAG | 🔴 |
| 12 | Minimum Spanning Tree | 🔴 |
| 13 | Kruskal and Prim | 🔴 |
| 14 | Shortest paths | 🔴 |
| 15 | Dijkstra and Bellman-Ford | 🔴 |
| 16 | Floyd-Warshall | 🔴 |
| 17 | Articulation points and bridges | 🟣 |
| 18 | Strongly Connected Components | 🟣 |
| 19 | Colouring | 🔴 |
| 20 | Bipartite graphs | 🔴 |
| 21 | Matching and perfect matching | 🔴 |
| 22 | Euler and Hamiltonian | 🟢 |
| 23 | Isomorphism | 🟢 |
| 24 | Planar graphs | 🟢 |
| 25 | Mixed PYQs and traps | 🔴 |

</details>

---

## 🟦 Part 1 – Graph Fundamentals

### 1. What is a Graph?
City ka road network socho: **Cities = Vertices**, **Roads = Edges**, **Direction = Directed edge**, **Length = Weight**. Graph objects ke beech relationships represent karta hai.

$$\boxed{G=(V,E)}$$

$V$ = set of vertices (nodes), $E$ = set of edges.

**Example:** $V=\lbrace A,B,C,D,E,F\rbrace$, $E=\lbrace AB,BC,AD,BE,CF,DE,EF,AE\rbrace$

```mermaid
graph LR
  A---B---C
  A---D---E---F
  B---E
  C---F
  A---E
  classDef n fill:#2563eb,stroke:#1e3a8a,color:#fff
  class A,B,C,D,E,F n
```

**Order** $=\lvert V\rvert=6$, **Size** $=\lvert E\rvert=8$.

### 2. Types of Graphs

| Type | Meaning |
|---|---|
| **Undirected** | Edge ki direction nahi; A–B dono taraf |
| **Directed (Digraph)** | A→B ka matlab B→A nahi (Instagram follow, one-way road) |
| **Weighted** | Har edge par weight (distance, cost, time); MST aur shortest path mein important |
| **Simple** | No self-loop, no parallel edges |
| **Multigraph** | Parallel edges allowed |
| **Pseudograph** | Self-loops aur parallel edges allowed |
| **Null** | $E=\varnothing$ (e.g. 5 isolated vertices) |

**Complete graph $K_n$:** har vertex baaki sabse connected. $\lvert E\rvert=\dfrac{n(n-1)}2$, $\deg(v)=n-1$. Example: $K_5$ mein 10 edges.

**Path graph $P_n$:** $v_1-v_2-\cdots-v_n$, $E=n-1$.

**Cycle graph $C_n$:** path ke ends joined, $E=n$, har degree 2.

**r-Regular graph:** har vertex ki degree $r$, so $nr=2E \Rightarrow E=\dfrac{nr}2$. Example: $n=8, r=3 \Rightarrow E=12$.

**Bipartite graph:** $V=U\cup W,\ U\cap W=\varnothing$; edges sirf $U$ aur $W$ ke beech. Complete bipartite $K_{m,n}$ mein $E=mn$.

> [!IMPORTANT]
> $G$ is bipartite $\iff$ $G$ has **no odd cycle**.

### 3. Degree of a Vertex
$\deg(v)$ = vertex par incident edges ki sankhya.

#### 3.1 Handshaking Lemma ⭐
$$\boxed{\sum_{v\in V}\deg(v)=2E}$$

Har edge ke 2 endpoints hain, isliye do baar count hoti hai. Degrees $2,3,3,2$: sum $=10 \Rightarrow E=5$.

#### 3.2 Odd Degree Theorem
Odd-degree vertices ki sankhya **hamesha even** hoti hai. Degrees $1,2,3,3,2,1$ mein 4 odd vertices.

> [!CAUTION]
> Exactly 3 odd-degree vertices possible nahi.

#### 3.3 Edge Limits (simple undirected)
$E_{\max}=\dfrac{n(n-1)}2$, connected graph ke liye $E_{\min}=n-1$.

#### 3.4 Directed Graphs
**Indegree** = incoming edges, **Outdegree** = outgoing edges.

$$\sum indegree=\sum outdegree=E$$

Directed simple graph without self-loops: $E_{\max}=n(n-1)$.

#### 3.5 Master Table

| Graph | Formula |
|---|---|
| $K_n$ edges / degree | $n(n-1)/2$ / $n-1$ |
| $P_n$ edges | $n-1$ |
| $C_n$ edges / degree | $n$ / 2 |
| Regular edges | $nr/2$ |
| $K_{m,n}$ edges | $mn$ |
| Undirected degree sum | $2E$ |
| Directed in/out degree sum | $E$ |

### 4. Walk, Trail, Path, Cycle
- **Walk:** consecutive vertices connected; vertex aur edge repeat allowed (A→B→C→B→A).
- **Trail:** edge repeat nahi, vertex repeat allowed.
- **Path:** vertex repeat nahi (isliye edge bhi nahi).
- **Cycle:** closed path (A→B→C→A).

| Property | Walk | Trail | Path | Cycle |
|---|:--:|:--:|:--:|:--:|
| Edge repeat | ✅ | ❌ | ❌ | ❌ |
| Vertex repeat | ✅ | ✅ | ❌ | Only start/end |
| Closed | Not necessary | Not necessary | ❌ | ✅ |

> [!TIP]
> Walk sabse flexible, Trail mein edge repeat band, Path mein vertex repeat band, Cycle = path + return to start.

### 5. Subgraphs and Complement
- **Subgraph $H$:** $V(H)\subseteq V(G),\ E(H)\subseteq E(G)$
- **Spanning subgraph:** $V(H)=V(G)$, edges kam ho sakti hain
- **Complement $\bar G$:** missing edges present ho jaati hain

$$E(\bar G)=\frac{n(n-1)}2-E(G),\qquad \deg_G(v)+\deg_{\bar G}(v)=n-1$$

Example: $n=6, E=8 \Rightarrow E(\bar G)=7$.

### 6. Connectivity
- **Connected:** har pair ke beech path. **Disconnected:** kisi pair ke beech path nahi.
- **Component:** maximal connected subgraph. Isolated vertex bhi ek component hai. BFS/DFS se count karo.
- Connected graph: $E\ge n-1$ (7 vertices → min 6 edges). Exactly $n-1$ edges → **tree**.

| Bridge (cut edge) | Articulation point (cut vertex) |
|---|---|
| **Edge** remove karne par components badhte hain | **Vertex** (aur incident edges) remove karne par components badhte hain |

```mermaid
graph LR
  A---B---C
  B---D
  classDef cut fill:#dc2626,stroke:#7f1d1d,color:#fff
  classDef n fill:#2563eb,stroke:#1e3a8a,color:#fff
  class B cut
  class A,C,D n
```
B articulation point hai; yahan har edge bridge hai.

### 7. Distance, Eccentricity, Radius, Diameter
- **Distance** $d(u,v)$: shortest path length
- **Eccentricity** $e(v)=\max_u d(v,u)$
- **Radius** $r=\min_v e(v)$
- **Diameter** $D=\max_v e(v)$

Path $A-B-C-D-E$:

| Vertex | A | B | C | D | E |
|---|:-:|:-:|:-:|:-:|:-:|
| Eccentricity | 4 | 3 | 2 | 3 | 4 |

So $r=2, D=4$. Connected undirected graph mein:

$$\boxed{r(G)\le D(G)\le 2r(G)}$$

> [!TIP]
> Radius = sabse **chhoti** eccentricity. Diameter = sabse **badi** eccentricity.

---

## 🟩 Part 2 – Trees and Spanning Trees

$$\boxed{\text{Tree}=\text{Connected}+\text{Acyclic}}$$

For $n$ vertices, equivalent properties:
1. Connected and acyclic
2. Connected with $n-1$ edges
3. Acyclic with $n-1$ edges
4. Har pair ke beech exactly one simple path

**Forest:** disjoint trees ka collection; $E=V-C$ ($C$ = components).

**Spanning tree:** connected graph ka subgraph jisme saare vertices hon, connected, no cycle, exactly $V-1$ edges. Square A-B-C-D with diagonal AC: edges AB, AD, DC ek spanning tree banate hain.

**Cayley's formula:** $\tau(K_n)=n^{n-2}$

| Graph | $K_2$ | $K_3$ | $K_4$ | $K_5$ | $K_6$ |
|---|:-:|:-:|:-:|:-:|:-:|
| Spanning trees | 1 | 3 | 16 | 125 | 1296 |

---

## 🟨 Part 3 – Graph Representations

**Square A-B, A-C, B-D, C-D:**

**Adjacency matrix** (order A, B, C, D):

$$\begin{bmatrix}0&1&1&0\cr1&0&0&1\cr1&0&0&1\cr0&1&1&0\end{bmatrix}$$

1 = edge hai. Undirected mein symmetric, $A[i][j]=A[j][i]$; no self-loops → diagonal 0. Weighted graph mein weight store karo.

**Adjacency list**
```text
A → B, C
B → A, D
C → A, D
D → B, C
```

**Edge list:** `(A,B) (A,C) (B,D) (C,D)`; weighted: `(A,B,5) (A,C,2) (B,D,7) (C,D,3)`. Bellman-Ford aur Kruskal mein convenient.

| Feature | Matrix | List | Edge list |
|---|---|---|---|
| Space | $O(V^2)$ | $O(V+E)$ | $O(E)$ |
| Check edge | $O(1)$ | $O(\deg v)$ | $O(E)$ |
| Neighbours | $O(V)$ | $O(\deg v)$ | $O(E)$ |
| BFS/DFS | $O(V^2)$ | $O(V+E)$ | Inconvenient |
| Best for | Dense | Sparse | Edge-based algorithms |

> [!TIP]
> Sparse: $E=O(V)$. Dense: $E=O(V^2)$.

---

## 🟧 Part 4 – Graph Traversals

### 10. BFS – Breadth First Search 🔴
**Level-by-level** exploration using a **Queue (FIFO)**.

```mermaid
graph TD
  A---B & C
  B---D & E
  C---F & G
  classDef l0 fill:#dc2626,color:#fff
  classDef l1 fill:#f59e0b,color:#000
  classDef l2 fill:#16a34a,color:#fff
  class A l0
  class B,C l1
  class D,E,F,G l2
```
Order: **A, B, C, D, E, F, G** (left-to-right).

```text
BFS(G, source):
    Q = empty queue
    mark source visited; enqueue source
    while Q not empty:
        u = Q.dequeue(); print u
        for each neighbour v of u:
            if v not visited:
                mark v visited      # enqueue karte waqt mark karo
                Q.enqueue(v)
```

**Stepwise example** (edges: A-B, A-C, B-D, B-E, C-E, E-F; alphabetical):

| Step | Queue | Visited |
|:-:|---|---|
| 0 | A | A |
| 1 | B, C | A, B, C |
| 2 | C, D, E | A, B, C, D, E |
| 3 | D, E | A, B, C, D, E |
| 4 | E | A, B, C, D, E |
| 5 | F | A, B, C, D, E, F |
| 6 | Empty | Same |

**Complexity:** list $O(V+E)$ (har vertex ek baar enqueue, har edge constant times); matrix $O(V^2)$.

**Applications:** unweighted shortest path, connected components, bipartite check, level-order traversal, minimum edges between two vertices.

**Properties**
- Unweighted graph mein shortest-path tree banata hai; distance = level
- Tree neighbour order par depend kar sakta hai
- Undirected edge $(u,v)$: $\lvert d(s,u)-d(s,v)\rvert\le1$

### 11. DFS – Depth First Search 🔴
Ek path par jitna deep ja sako jao, phir **backtrack**. Recursion ya explicit **Stack (LIFO)**.

```text
DFS(G, u):
    mark u visited; print u
    for each neighbour v of u:
        if v not visited:
            DFS(G, v)
```

**Example** (A → B, C; B → D, E):

| Step | Action |
|:-:|---|
| 1 | Visit A |
| 2 | Go to B |
| 3 | Go to D |
| 4 | Backtrack to B |
| 5 | Go to E |
| 6 | Backtrack to A |
| 7 | Go to C |

Order: **A, B, D, E, C**. Complexity: list $O(V+E)$, matrix $O(V^2)$.

**Applications:** cycle detection, components, topological sort, SCC, articulation points, bridges, path existence.

### 12. BFS vs DFS

| Feature | BFS | DFS |
|---|---|---|
| Strategy | Level-wise | Depth-wise |
| Structure | Queue | Stack |
| Unweighted shortest path | ✅ | ❌ Not guaranteed |
| Components / cycle detection | ✅ | ✅ |
| Topological sort | Kahn's (BFS-style, indegree) | Finishing times |
| Time (list) | $O(V+E)$ | $O(V+E)$ |
| Memory | Wide levels par zyada | Depth par depend |

> [!WARNING]
> **DFS tree shortest-path tree nahi hota.** Triangle S, A, B mein DFS S→A→B jaaye toh B ki tree distance 2 hai, actual distance 1.

### 13. DFS Edge Classification (directed)

| Edge | Meaning |
|---|---|
| Tree | Naya vertex discover karta hai |
| Back | Ancestor ko point |
| Forward | Descendant ko point, non-tree |
| Cross | Unrelated branches connect |

Undirected DFS mein har non-tree edge ancestor-descendant (back edge) hoti hai; **no cross edges**.

**Timestamps:** $d[u]$ = first visit, $f[u]$ = saare neighbours explore hone ke baad.

### 14. Connected Components
```text
count = 0
for each vertex v:
    if v not visited:
        count++
        BFS/DFS(v)
```
$O(V+E)$. Example: {A–B–C}, {D–E}, {F} → **3 components**.

---

## 🟪 Part 5 – DAG and Topological Sorting

**DAG** = directed + no directed cycle. Dependencies ke liye (DSA before advanced algorithms, compilation order).

```mermaid
graph LR
  A-->C
  B-->C
  C-->D
  classDef n fill:#7c3aed,color:#fff
  class A,B,C,D n
```

**Topological order:** har edge $u\to v$ ke liye $u$ pehle. Yahan `A,B,C,D` ya `B,A,C,D`.

> [!IMPORTANT]
> Topological ordering exists $\iff$ graph is a DAG.

### Kahn's Algorithm (indegree)
```text
compute indegree of all vertices
enqueue all indegree-0 vertices
count = 0
while Q not empty:
    u = dequeue; output u; count++
    for each neighbour v of u:
        indegree[v]--
        if indegree[v] == 0: enqueue v
if count != V: graph has a cycle
```
Complexity $O(V+E)$.

**DFS method:** DAG mein **decreasing finishing time** = topological order.

> [!CAUTION]
> Order unique hona zaroori nahi. Unique tabhi jab Kahn ke har step par **exactly one** zero-indegree vertex ho.

---

## 🟥 Part 6 – Minimum Spanning Tree

**MST** = minimum total weight wala spanning tree (5 cities ko minimum road cost mein connect karna).

**Properties**
- Exactly $V-1$ edges, all vertices, connected, acyclic
- Negative weights allowed
- Equal weights → multiple MSTs **possible**; distinct weights → **unique**
- Connected graph mein kam se kam ek MST; disconnected mein minimum spanning **forest**
- Self-loop kabhi use nahi hota

### 17. Kruskal 🔴
Sabse chhoti edge lo jo cycle na banaye.

1. Edges sort karo
2. Smallest edge check karo
3. Cycle nahi → include, warna reject
4. $V-1$ edges tak repeat

**Example:** AB=1, BC=2, CD=3, AC=4, BD=5. Select AB, BC, CD → **MST = 6**.

```mermaid
graph LR
  A ==1=== B
  B ==2=== C
  C ==3=== D
  A -. 4 .- C
  B -. 5 .- D
  classDef n fill:#059669,color:#fff
  class A,B,C,D n
```

```text
Kruskal(G):
    sort edges by weight; MST = {}
    make a set for every vertex
    for (u,v) in sorted edges:
        if Find(u) != Find(v):
            add (u,v); Union(u,v)
        if |MST| == V-1: stop
    return MST
```

**DSU:** `Find(x)` = set representative, `Union(x,y)` = sets merge. `Find(u)==Find(v)` → edge cycle banayegi. Optimize with path compression + union by rank/size.

**Complexity:** $O(E\log E)=O(E\log V)$.

### 18. Prim
Ek vertex se start karo; tree ko bahar wale vertex se jodne wali minimum edge baar-baar add karo.

From A: AB=1 → BC=2 → CD=3, total **6**.

```text
Prim(G, start):
    mark start selected
    while some vertex not selected:
        pick min edge between selected and unselected
        add it; mark new vertex selected
```

| Implementation | Complexity |
|---|---|
| Adjacency matrix | $O(V^2)$ |
| Binary heap + list | $O(E\log V)$ |
| Fibonacci heap + list | $O(E+V\log V)$ |

| | Kruskal | Prim |
|---|---|---|
| Start vertex | Not needed | Needed |
| Approach | Edge selection | Tree expansion |
| Structure | DSU | Priority queue |
| Choice | Globally smallest safe edge | Smallest edge from current tree |

### 19. GATE Properties
- **Cut property:** cut $(S, V-S)$ ki **unique minimum** crossing edge har MST mein hoti hai.
- **Cycle property:** cycle ki **unique maximum** edge kisi MST mein nahi hoti (weights 2, 4, 8 → 8 out).
- **Distinct weights ⇒ unique MST.** Equal weights par multiple possible, compulsory nahi.

---

## 🔷 Part 7 – Shortest Paths

Unweighted: edges count karo. Weighted: weights add karo. Example: A→B direct 4, via C $2+1=3$.

> [!NOTE]
> MST sab vertices ko minimum total weight se connect karta hai; shortest path specific vertices ke beech minimum route. **MST ≠ shortest-path tree.**

```mermaid
flowchart TD
  Q{Problem type?}
  Q-->|Unweighted|B[BFS]
  Q-->|Non-negative weights|D[Dijkstra]
  Q-->|Negative edges|BF[Bellman-Ford]
  Q-->|All pairs|FW[Floyd-Warshall]
  Q-->|DAG|T[Topological relaxation]
  classDef a fill:#0ea5e9,color:#fff
  class B,D,BF,FW,T a
```

**Relaxation:**
$$\boxed{dist[v]=\min(dist[v],\,dist[u]+w(u,v))}$$

### 22. Dijkstra 🔴
Single source, **non-negative** weights. `dist[source]=0`, baaki ∞; minimum unprocessed vertex lo, edges relax karo.

**Example:** AB=4, AC=1, AD=2, CD=3, BD=1 (start A)

| Processed | A | B | C | D |
|---|:-:|:-:|:-:|:-:|
| Initial | 0 | ∞ | ∞ | ∞ |
| A | 0 | 4 | 1 | 2 |
| C | 0 | 4 | 1 | 2 |
| D | 0 | **3** | 1 | 2 |
| B | 0 | 3 | 1 | 2 |

```text
Dijkstra(G, s):
    dist[all] = ∞; dist[s] = 0; insert s in PQ
    while PQ not empty:
        u = extract-min
        for (u,v,w):
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                update PQ
```

Matrix $O(V^2)$; binary heap $O((V+E)\log V)$.

> [!CAUTION]
> Negative edges par greedy finalization galat ho sakta hai. Negative cycle detection iska kaam nahi.

### 23. Bellman-Ford
Negative edges handle karta hai aur source se reachable negative cycle detect karta hai.

```text
BellmanFord(G, s):
    dist[all] = ∞; dist[s] = 0
    repeat V-1 times:
        for each edge (u,v): relax
    for each edge (u,v):
        if dist[u] + w(u,v) < dist[v]:
            report reachable negative cycle
```

**Why $V-1$?** Shortest simple path mein max $V-1$ edges.

**Negative cycle:** A→B (2), B→C (−5), C→A (1): total $-2$. Har round cost ghatata hai, so finite shortest distance nahi. Check edge ka start vertex source se reachable hona chahiye.

Time $O(VE)$, space $O(V)$.

### 24. Floyd-Warshall 🔴
**All-pairs.** Initial: diagonal 0, direct edge = weight, else ∞.

$$\boxed{D[i][j]=\min(D[i][j],\,D[i][k]+D[k][j])}$$

A→B 4, B→C 2 ⇒ $d(A,C)=6$.

```text
for k = 1..V:
    for i = 1..V:
        for j = 1..V:
            D[i][j] = min(D[i][j], D[i][k] + D[k][j])
```

Time $O(V^3)$, space $O(V^2)$. Negative cycle: koi $D[i][i]<0$.

### Comparison

| Algorithm | Type | Negative edges | Negative cycle detect | Time |
|---|---|:-:|:-:|---|
| BFS | Single source, unweighted | N/A | ❌ | $O(V+E)$ |
| Dijkstra | Single source | ❌ | ❌ | $O((V+E)\log V)$ |
| Bellman-Ford | Single source | ✅ | ✅ reachable | $O(VE)$ |
| Floyd-Warshall | All pairs | ✅ | ✅ | $O(V^3)$ |
| DAG | Single source | ✅ | No cycles | $O(V+E)$ |

---

## 🟣 Part 8 – Advanced Algorithms

### 25. Articulation Points (Tarjan)
- $disc[u]$: discovery time
- $low[u]$: subtree se tree edges + at most one back edge se reachable lowest discovery time

$$low[u]=\min\big(disc[u],\ disc[\text{back-edge end}],\ low[\text{child}]\big)$$

- **Root:** articulation $\iff$ DFS children $\ge2$
- **Non-root $u$:** kisi child $v$ ke liye $low[v]\ge disc[u]$ (subtree ka $u$ ke proper ancestor tak back edge nahi)

Time $O(V+E)$.

### 26. Bridges
Tree edge $(u,v)$ bridge hai agar $low[v]>disc[u]$.

| Concept | Condition |
|---|---|
| Non-root articulation | $low[v]\ge disc[u]$ |
| Root articulation | children $\ge2$ |
| Bridge | $low[v]>disc[u]$ |

> [!WARNING]
> Articulation mein **≥**, Bridge mein **>**.

### 27. Strongly Connected Components
**SCC:** maximal vertex set jahan har vertex se har vertex reachable. A→B→C→A ek SCC; D→E mein D, E alag (return path nahi).

**Kosaraju**
1. Original graph par DFS, finishing order stack mein
2. Graph reverse karo
3. Decreasing finish time mein DFS; har DFS tree = ek SCC

**Tarjan SCC:** single DFS + low-link + stack. Dono $O(V+E)$.

---

## 🎨 Part 9 – Graph Colouring

Adjacent vertices ko same colour nahi. **Chromatic number $\chi(G)$** = minimum colours.

| Graph | $\chi(G)$ |
|---|:-:|
| $K_n$ | $n$ |
| Even cycle | 2 |
| Odd cycle | 3 |
| $P_n,\ n\ge2$ | 2 |
| Tree (≥2 vertices) | 2 |
| Bipartite (≥1 edge) | 2 |
| Null graph (≥1 vertex) | 1 |

- $G$ bipartite $\iff \chi(G)\le2$
- Odd cycles ($C_3, C_5, C_7$) ko 3 colours chahiye

**Greedy colouring:** vertex lo, neighbours mein unused smallest colour do, repeat. Bound: $\chi(G)\le\Delta(G)+1$.

> [!CAUTION]
> Greedy vertex order par depend karta hai; optimal guarantee nahi.

---

## 🤝 Part 10 – Matching

**Matching:** edges jinme koi common vertex nahi. **Maximum matching size** $\nu(G)$.

| Maximal | Maximum |
|---|---|
| Aur edge add nahi ho sakti | Sabse zyada edges |
| Suboptimal ho sakta hai | Globally optimal |

**Perfect matching:** har vertex matched, $2\lvert M\rvert=\lvert V\rvert$. Even vertices necessary hai, sufficient nahi.

**Hall's theorem:** bipartite $G=(U,W,E)$ mein $U$ cover karne wali matching $\iff \lvert N(S)\rvert\ge\lvert S\rvert\ \forall S\subseteq U$.

**Path graph matching count** (empty matching included):

$$\boxed{M_n=M_{n-1}+M_{n-2}},\quad M_0=M_1=1,\quad M_n=F_{n+1}$$

First vertex unmatched → $M_{n-1}$; matched → $M_{n-2}$.

---

## 🔁 Part 11 – Euler and Hamiltonian Graphs

**Euler path:** har **edge** exactly once. **Euler circuit:** same start and end.

| Connected graph (isolated vertices ignore) | Result |
|---|---|
| All degrees even | Euler circuit |
| Exactly 2 odd | Euler path only |
| More than 2 odd | Neither |

A–B–C (degrees 1, 2, 1) → Euler path.

**Hamiltonian path/cycle:** har **vertex** exactly once (cycle start par lautta hai).

| Euler | Hamiltonian |
|---|---|
| Edges | Vertices |
| Degree-based test | Koi simple degree test nahi |

> [!WARNING]
> Euler ≠ Hamiltonian. Hamiltonian path ho sakta hai bina Hamiltonian cycle ke.

---

## 🧩 Part 12 – Isomorphism and Planarity

### Isomorphism
Bijection $f$ jo adjacency preserve kare: $(u,v)\in E(G)\iff(f(u),f(v))\in E(H)$.

Necessary: same vertices, edges, degree sequence, components, cycle structure. **Degree sequence match proof nahi hai.**

### Planar Graphs
Plane mein bina edge crossing draw ho sake.

- Connected planar: $V-E+F=2$ (outer face included)
- Simple connected planar, $V\ge3$: $E\le3V-6$
- Triangle-free: $E\le2V-4$
- Non-planar: $K_5,\ K_{3,3}$

> [!NOTE]
> Ye supplementary hain; pehle listed syllabus topics karo.

---

## 📝 Part 13 – GATE PYQs (Solved)

### PYQ 1 · GATE 2025 Set 2 · BFS vs DFS `MSQ` `1 mark`
Undirected simple graph ke liye TRUE statements:
- A. DFS tree hamesha shortest-path tree hai
- B. DFS tree ki har non-tree edge forward/back edge hai
- C. Non-tree BFS edge $(u,v)$ ki source distances max 1 se differ
- D. BFS aur DFS dono components find kar sakte hain

<details><summary>✅ <b>Solution</b></summary>

- A ❌ (triangle counterexample: tree distance 2, actual 1)
- B ✅ ancestor-descendant only
- C ✅ $\lvert d(s,u)-d(s,v)\rvert\le1$
- D ✅

**Answer: B, C, D**
</details>

### PYQ 2 · GATE 2025 Set 1 · BFS Tree Height `MCQ` `2 marks`
Undirected unweighted graph, 100 vertices, diameter 30, T = any BFS tree. Always correct?
A. height = 15 · B. height = 30 · C. height ≥ 15 · D. height ≥ 30

<details><summary>✅ <b>Solution</b></summary>

Root $r$, height $h$, $d(u,v)=30$:

$$30=d(u,v)\le d(u,r)+d(r,v)\le 2h \Rightarrow h\ge15$$

**Answer: C**

**Shortcut:** $\lceil D/2\rceil\le h\le D$
</details>

### PYQ 3 · GATE 2023 Q56 · BFS Orderings `NAT` `2 marks`
$U=\lbrace1,2,3\rbrace$, vertices = power set, edge agar ek set doosre ka proper subset ho. ∅ se BFS orderings?

<details><summary>✅ <b>Solution</b></summary>

∅ baaki sabhi 7 vertices se adjacent hai, so sab level 1 par, kisi bhi order mein: $7!=5040$.

**Answer: 5040**
</details>

### PYQ 4 · GATE 2021 CS1 Q17 · Number of MSTs `NAT` `1 mark`
3×3 weighted grid (weights 0.1, 0.9). MSTs count karo.

<details><summary>✅ <b>Solution</b></summary>

Kruskal: saari 7 edges of weight 0.1 lo → 2 components:
- {T1, T2, T3}
- {B1, M1, M2, B2, B3, M3}

Ek 0.9 edge chahiye; 3 choices: T1–M1, T2–M2, T3–M3.

**Answer: 3**

**Pattern:** equal weights + components jodne ke multiple tareeke = multiple MSTs.
</details>

### PYQ 5 · GATE 2021 CS1 Q41 · Articulation Point `MSQ` `2 marks`
Connected undirected graph ka DFS tree. Correct statements?
- A. Root kabhi articulation point nahi
- B. Root articulation point iff ≥2 DFS children
- C. Leaf articulation point ho sakta hai
- D. $u$ articulation point, $x$ ancestor, $y$ descendant ⇒ har $x$–$y$ path $u$ se jaata hai

<details><summary>✅ <b>Solution</b></summary>

- A ❌
- B ✅
- C ❌
- D ❌ back edge $u$ ko bypass kar sakti hai

**Answer: B**
</details>

### PYQ 6 · GATE 2022 Q50 · Petersen Graph `MSQ` `2 marks`
- A. $\chi=3$
- B. Hamiltonian path hai
- C. Given alternate drawing isomorphic hai
- D. Largest independent set = 3

<details><summary>✅ <b>Solution</b></summary>

10 vertices, 15 edges, 3-regular, $\chi=3$, Hamiltonian path ✅, Hamiltonian cycle ❌, independence number **4**.

**Answer: A, B, C**
</details>

### PYQ 7 · GATE 2026 CS1 Q57 · Matchings `NAT`
8-vertex path graph mein matchings ki sankhya?

<details><summary>✅ <b>Solution</b></summary>

| n | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $M_n$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | **34** |

**Answer: 34**
</details>

---

## ⚡ Part 14 – Formula Cheat Sheet

### Fundamentals and Trees

| Concept | Formula |
|---|---|
| Max edges (undirected / directed) | $n(n-1)/2$ / $n(n-1)$ |
| $K_n$ degree / edges | $n-1$ / $n(n-1)/2$ |
| Degree sum | $2E$ |
| Directed in/out sum | $E$ |
| Regular / complete bipartite edges | $nr/2$ / $mn$ |
| Complement edges | $n(n-1)/2-E$ |
| Connected min edges | $n-1$ |
| Forest edges | $V-C$ |
| Tree edges | $V-1$ |
| Spanning trees of $K_n$ | $n^{n-2}$ |
| Full binary tree | $L=I+1,\ N=2I+1$ |

### Complexity

| Algorithm | Time |
|---|---|
| BFS / DFS (list) | $O(V+E)$ |
| BFS / DFS (matrix) | $O(V^2)$ |
| Topological sort, Kosaraju, Tarjan | $O(V+E)$ |
| Kruskal | $O(E\log E)$ |
| Prim (heap / matrix) | $O(E\log V)$ / $O(V^2)$ |
| Dijkstra (heap) | $O((V+E)\log V)$ |
| Bellman-Ford | $O(VE)$ |
| Floyd-Warshall | $O(V^3)$ |
| DAG shortest path | $O(V+E)$ |

### Theory

| Property | Result |
|---|---|
| Connected + acyclic | Tree |
| Bipartite | No odd cycle |
| Euler circuit | Connected, all degrees even |
| Euler path | Connected, 0 or 2 odd vertices |
| $\chi(K_n)$, odd cycle, even cycle | $n$, 3, 2 |
| Greedy bound | $\Delta+1$ |
| Perfect matching edges | $V/2$ |
| Path matchings | $F_{n+1}$ |
| Connected planar | $V-E+F=2$ |

---

## 🚨 Part 15 – 20 Exam Traps

| No. | Statement | Verdict |
|--:|---|:--:|
| 1 | Every DFS tree is a shortest-path tree | 🔴 False |
| 2 | BFS finds shortest paths in unweighted graphs | 🟢 True |
| 3 | BFS and DFS both find components | 🟢 True |
| 4 | Every tree is connected | 🟢 True |
| 5 | Every connected graph is a tree | 🔴 False |
| 6 | Tree with n vertices has n−1 edges | 🟢 True |
| 7 | Every connected graph has a spanning tree | 🟢 True |
| 8 | Undirected graph can have exactly 3 odd vertices | 🔴 False |
| 9 | Every even-degree graph is connected | 🔴 False |
| 10 | Bipartite graph has no odd cycle | 🟢 True |
| 11 | Every DAG has a topological order | 🟢 True |
| 12 | Every directed graph has a topological order | 🔴 False |
| 13 | Distinct weights imply unique MST | 🟢 True |
| 14 | Equal weights always imply multiple MSTs | 🔴 False |
| 15 | Dijkstra works with negative edges (in general) | 🔴 False |
| 16 | Bellman-Ford detects reachable negative cycles | 🟢 True |
| 17 | Floyd-Warshall finds all-pairs shortest paths | 🟢 True |
| 18 | Undirected DFS has cross edges | 🔴 False |
| 19 | DFS root is articulation point iff ≥2 DFS children | 🟢 True |
| 20 | Hamiltonian path must use every edge | 🔴 False |

<div align="center">

**🎯 All the best for GATE 2027!**

</div>
