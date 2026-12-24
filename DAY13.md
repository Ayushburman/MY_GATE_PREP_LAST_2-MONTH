<div align="center">

# 🌳 TREES: Complete Mastery Notes

![GATE](https://img.shields.io/badge/GATE-CSE_2027-ff4757?style=for-the-badge)
![DSA](https://img.shields.io/badge/DSA-Programming_%26_DS-1e90ff?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner_→_Advanced-2ed573?style=for-the-badge)

**Goal:** Trees itna strong karna hai ki unfamiliar MCQ, MSQ ya NAT pattern bhi solve kar sako.

</div>

## 🗺️ Index

| 🔵 Basics | 🟢 Traversals & BST | 🟠 Heaps | 🔴 Revision |
|---|---|---|---|
| [Syllabus](#-1-syllabus) | [Traversals](#-6-traversals) | [Binary Heap](#-12-binary-heap) | [GATE Traps](#-17-gate-traps) |
| [Terminology](#-2-what-is-a-tree) | [Construction](#-7-construction-from-traversals) | [Operations](#-13-heap-operations) | [Patterns](#-18-question-patterns) |
| [Types](#-3-types-of-binary-trees) | [BST](#-8-binary-search-tree) | [Build Heap](#-14-build-heap--heap-sort) | [Final Sheet](#-19-final-revision-sheet) |
| [Formulas](#-4-formula-sheet) | [AVL](#-11-avl-trees) | [Heap Properties](#-15-heap-properties) | [Mastery Test](#-20-study-plan--mastery-test) |

---

## 📘 1. Syllabus

**GATE 2027 (Programming & DS):** Trees, BST, Binary Heaps. Searching, sorting, hashing and complexity come under Algorithms.

| Priority | Topics |
|---|---|
| 🔴 **Must master** | Binary trees, traversals, BST, binary heaps |
| 🟡 **Important** | Terminology, properties, height, counting, recursion, construction, complexity |
| 🟢 **Basics only** | AVL, expression trees, Huffman, B-trees |

> [!IMPORTANT]
> B-trees and B+ trees belong mainly to **DBMS indexing**.

## 🌱 2. What is a Tree?

A **non-linear, hierarchical** data structure of nodes connected by edges. Family tree jaisa socho.

```mermaid
graph TD
  A((A)):::root --> B((B)) & C((C))
  B --> D((D)):::leaf & E((E))
  C --> F((F)):::leaf & G((G)):::leaf
  E --> H((H)):::leaf
  classDef root fill:#ff4757,color:#fff
  classDef leaf fill:#2ed573,color:#000
```

*H is the left child of E.* 🔴 Root · 🟢 Leaf

**Uses:** fast search (balanced BST is $O(\log n)$ vs linked list $O(n)$), hierarchies, priority queues, file systems, database indexing, expression evaluation.

| Term | Meaning | Example |
|---|---|---|
| Root | Topmost node | A |
| Parent / Child | Immediate upper / lower node | B is parent of D |
| Siblings | Same parent | D, E |
| Leaf | No children | D, F, G, H |
| Internal node | At least one child | A, B, C, E |
| Ancestor / Descendant | Above / below on a path | A is ancestor of H |
| Subtree | Node + all descendants | Subtree at B |
| Degree of node / tree | Children count / maximum of it | 2 |
| Path | Connected node sequence | A-B-E-H |
| Forest | Collection of separate trees | Remove A |

### 📏 Height vs Depth

- **Depth** = edges from root to node. `Depth(A)=0, Depth(B)=1, Depth(H)=3`
- **Height** = edges on longest path down to a leaf. `Height(H)=0, E=1, B=2, A=3`

> [!TIP]
> **Depth** = root se kitna neeche aaye. **Height** = is node se kitna neeche jaana hai.

> [!WARNING]
> Kuch books leaf height `1` (nodes) lete hain, kuch `0` (edges). **Question ka convention check karo.**

## 🌿 3. Types of Binary Trees

A **general tree** allows any number of children. A **binary tree** allows **at most 2** (left, right).

| Type | Rule | Key facts |
|---|---|---|
| 🔵 **Full** (strict/proper) | Every node has 0 or 2 children | $L=I+1,\ N=2I+1=2L-1,\ E=2I$ |
| 🟢 **Complete** | All levels full, except last may fill left → right | Used by heaps |
| 🟣 **Perfect** | All internal nodes have 2 children, leaves same level | $N=2^{h+1}-1,\ L=2^h,\ I=2^h-1$ |
| 🟠 **Balanced** | Height small relative to $n$ | AVL: height difference ≤ 1 |
| 🔴 **Skewed** | Every internal node has 1 child, same side | $h=n-1$ (worst case) |

```text
   Complete            NOT complete
       1                    1
     /   \                /   \
    2     3              2     3
   / \   /                \   /
  4   5 6                  5 6
```

**Examples:** full tree with 5 internal nodes → $L=6, N=11$. Perfect tree of height 3 → $N=15, L=8$.

## 🧮 4. Formula Sheet

*Root at level 0, height in edges.*

| Property | Formula |
|---|---|
| Max nodes at level $i$ | $2^i$ |
| Max nodes, height $h$ | $2^{h+1}-1$ |
| Max leaves, height $h$ | $2^h$ |
| Min nodes, height $h$ | $h+1$ |
| Edges | $n-1$ |
| Max height | $n-1$ |
| Min height | $\lceil\log_2(n+1)\rceil-1$ |

**Examples**
- Height 4 → max nodes $=2^5-1=$ **31**
- 20 nodes → $h_{min}=\lceil\log_2 21\rceil-1=$ **4**
- 100 nodes → **99** edges (har non-root ka exactly ek parent)
- Full tree, 15 nodes → $I=7$, leaves **8**

> [!IMPORTANT]
> For **every** non-empty binary tree: $n_0=n_2+1$
>
> Proof: $n=n_0+n_1+n_2$ and $n-1=n_1+2n_2$. Subtract.

## 💾 5. Memory Representation

### Linked
```c
struct Node {
    int data;
    struct Node *left;
    struct Node *right;
};
```
✅ Dynamic, easy insert/delete, no contiguous memory. ❌ Pointer overhead and handling.

### Array (important for heaps)

| Indexing | Left | Right | Parent |
|---|---|---|---|
| 0-based | $2i+1$ | $2i+2$ | $\lfloor (i-1)/2\rfloor$ |
| 1-based | $2i$ | $2i+1$ | $\lfloor i/2\rfloor$ |

0-based, $i=2$: children 5, 6 and parent 0.

> [!CAUTION]
> 0-based aur 1-based formulas mix mat karo.

## 🚶 6. Traversals

Using the tree from Section 2:

| Traversal | Order | Uses | Output |
|---|---|---|---|
| 🔵 Inorder | **L N R** | Stack / recursion | `D B H E A F C G` |
| 🟢 Preorder | **N L R** | Stack / recursion | `A B D E H C F G` |
| 🟠 Postorder | **L R N** | Stack / recursion | `D H E B F G C A` |
| 🟣 Level order | Level by level | **Queue** | `A B C D E F G H` |

```c
void inorder(struct Node *r) {
    if (r == NULL) return;
    inorder(r->left);
    printf("%d ", r->data);
    inorder(r->right);
}
// Preorder: print first.  Postorder: print last.

void levelOrder(struct Node *root) {
    if (root == NULL) return;
    struct Node *q[1000];          // assumes at most 1000 nodes
    int front = 0, rear = 0;
    q[rear++] = root;
    while (front < rear) {
        struct Node *t = q[front++];
        printf("%d ", t->data);
        if (t->left)  q[rear++] = t->left;
        if (t->right) q[rear++] = t->right;
    }
}
```

⏱️ All take $O(n)$ time. Space: recursive DFS $O(h)$, BFS $O(w)$ (max width, worst $O(n)$).

## 🧩 7. Construction from Traversals

| Given | Unique tree? (distinct keys) |
|---|---|
| Inorder + Preorder | ✅ Preorder **first** = root |
| Inorder + Postorder | ✅ Postorder **last** = root, process right → left |
| Preorder + Postorder | ❌ Single child left ya right pata nahi (✅ if full binary tree) |

**Example:** Pre `A B D E C F`, In `D B E A F C`

1. Root `A`; inorder splits into `D B E` and `F C`
2. Left root `B` (children D, E)
3. Right root `C` (left child F)

```text
        A
      /   \
     B     C
    / \   /
   D   E F          Postorder: D E B F C A
```

> [!TIP]
> Traversal poochha ho to poora tree banaye bina subtrees alag karke time bachao.

## 🔍 8. Binary Search Tree

**Rule:** all keys in left subtree `<` node `<` all keys in right subtree, at **every** node.

```mermaid
graph TD
  a((50)):::root --> b((30)) & c((70))
  b --> d((20)) & e((40))
  c --> f((60)) & g((80))
  classDef root fill:#1e90ff,color:#fff
```

> [!IMPORTANT]
> **Inorder of a BST is sorted:** `20 30 40 50 60 70 80`

### Search
60 dhundo: 50 → right, 70 → left, 60 ✅ (3 comparisons)

```c
struct Node* search(struct Node* root, int key) {
    if (root == NULL || root->data == key) return root;
    if (key < root->data) return search(root->left, key);
    return search(root->right, key);
}
```

### Insertion
Compare and move left/right until an empty spot. `50,30,70,20,40,60,80` gives the tree above. Cost $O(h)$.

> [!WARNING]
> Inserting `10,20,30,40,50` gives a **skewed** BST: $h=n-1$, search $O(n)$.

### Construction facts
- `50,25,75,13,40,60,90` → Pre `50 25 13 40 75 60 90`, In `13 25 40 50 60 75 90`, Post `13 40 25 60 90 75 50`
- **Preorder or postorder alone** rebuilds a BST (not a general binary tree).
- Sirf key set pata ho: inorder fixed hai; root, preorder, postorder fixed nahi (GATE 2024).

### Range query
Report $k$ values in a range, balanced BST: $O(\log n+k)$

## ✂️ 9. BST Deletion ($O(h)$)

| Case | Action | Example |
|---|---|---|
| 🟢 0 children | Delete | Remove 20 |
| 🟡 1 child | Child takes its place | 30 with only child 40 → 40 moves up |
| 🔴 2 children | Copy successor **or** predecessor, then delete that node | Delete 50 → use 60 or 40 |

## ↔️ 10. Successor & Predecessor

| | If subtree exists | Otherwise |
|---|---|---|
| **Successor** | Minimum of right subtree | First ancestor having node in its **left** subtree |
| **Predecessor** | Maximum of left subtree | First ancestor having node in its **right** subtree |

For 50: successor 60, predecessor 40. 80 has no successor; 20 has no predecessor.

### BST complexity

| Operation | Balanced | Worst ordinary |
|---|---|---|
| Search / Insert / Delete | $O(\log n)$ | $O(n)$ |
| Min / Max | $O(\log n)$ | $O(n)$ |
| Inorder | $O(n)$ | $O(n)$ |

## ⚖️ 11. AVL Trees

$BF=h(left)-h(right)\in\{-1,0,+1\}$ at every node.

| Case | Imbalance | Fix |
|---|---|---|
| LL | Left of left | Right rotation |
| RR | Right of right | Left rotation |
| LR | Right of left | Left, then right |
| RL | Left of right | Right, then left |

```text
LL: insert 30, 20, 10
      30              20
     /               /  \
    20      ──►     10   30
   /
  10
```

Search, insert, delete: $O(\log n)$.

## ⛰️ 12. Binary Heap

A **complete** binary tree with the heap property.

- 🔺 **Max heap:** parent ≥ children, e.g. `[90,70,80,40,50,60]`
- 🔻 **Min heap:** parent ≤ children, e.g. `[10,20,15,30,40,25]`

Siblings ke beech koi order zaroori nahi.

| | BST | Heap |
|---|---|---|
| Shape | Any (can skew) | Always complete |
| Order | Entire subtrees | Parent-child only |
| Inorder sorted | ✅ | Not necessarily |
| Search any key | $O(h)$ | $O(n)$ |
| Min / Max | Leftmost / rightmost | Root (min heap / max heap) |

**Array (0-based):** internal nodes $0$ to $\lfloor n/2\rfloor-1$; leaves $\lfloor n/2\rfloor$ to $n-1$; **leaf count** $\lceil n/2\rceil$.

## 🔧 13. Heap Operations

**Insert (sift up):** add at end, swap with parent while larger.

`[50,30,40,10]` + 60 → **`[60,50,40,10,30]`**

**Delete max (sift down):** remove root, move last to root, swap with **larger** child.

`[90,70,80,40,50,60]` → **`[80,70,60,40,50]`**

| Operation | Time |
|---|---|
| Get root | $O(1)$ |
| Insert / Delete root / Heapify | $O(\log n)$ |
| Search any value | $O(n)$ |
| Build heap | $O(n)$ |

## 🏗️ 14. Build Heap & Heap Sort

| Method | Time |
|---|---|
| Repeated insertion (worst) | $O(n\log n)$ |
| **Bottom-up** | $O(n)$ ⭐ |

`[4,10,3,5,1]`: start at $i=\lfloor n/2\rfloor-1=1$, then 0. Result **`[10,5,3,4,1]`**

**Why $O(n)$:** most nodes are near leaves.

$$\frac n2(0)+\frac n4(1)+\frac n8(2)+\frac n{16}(3)+\dots=O(n)$$

### Heap Sort (ascending → max heap)
Build heap → swap root with last → shrink heap → heapify → repeat.

```text
[4,10,3,5,1] → [10,5,3,4,1] → [5,4,3,1|10] → [4,1,3|5,10] → [3,1|4,5,10] → [1,3,4,5,10]
```

$O(n\log n)$ best (distinct keys), average, worst · $O(1)$ extra space (iterative heapify) · **Not stable**

## 💎 15. Heap Properties

- Height $=\lfloor\log_2 n\rfloor$ ($n=32$ → 5)
- Max of a **min heap** is at a leaf: $\lceil n/2\rceil$ possible positions ($n=105$ → **53**)
- With distinct keys, 2nd largest of a max heap is a child of root
- A heap is **not** a BST
- BST → Heap: $O(n)$ (inorder + build heap)
- Heap → BST: $O(n\log n)$ (sort + balanced build)

## 🎯 16. Expression Trees, Counting & Recursion

For $(A+B)\times(C-D)$, operators are internal nodes, operands are leaves.

| Traversal | Notation | Result |
|---|---|---|
| Preorder | Prefix | `* + A B - C D` |
| Inorder | Infix (add brackets) | `(A+B)*(C-D)` |
| Postorder | Postfix | `A B + C D - *` |

**Catalan:** binary tree shapes with $n$ nodes (also BSTs with $n$ distinct keys)

$$C_n=\frac{1}{n+1}\binom{2n}{n}$$

| n | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Cₙ | 1 | 1 | 2 | 5 | 14 | 42 | 132 |

### Recursive C functions

```c
int count(struct Node *r)  { return !r ? 0 : 1 + count(r->left) + count(r->right); }

int height(struct Node *r) {                 // empty = -1, leaf = 0
    if (!r) return -1;
    int a = height(r->left), b = height(r->right);
    return 1 + (a > b ? a : b);
}

int leaves(struct Node *r) {
    if (!r) return 0;
    if (!r->left && !r->right) return 1;
    return leaves(r->left) + leaves(r->right);
}

int sum(struct Node *r) { return !r ? 0 : r->data + sum(r->left) + sum(r->right); }

int foo(struct Node *r) {                    // prints subtree sums in POSTORDER
    if (!r) return 0;
    int ans = r->data + foo(r->left) + foo(r->right);
    printf("%d ", ans);
    return ans;
}
```

## 🚨 17. GATE Traps

| Statement | Verdict |
|---|---|
| Every binary tree is a BST | ❌ |
| Every BST is a binary tree | ✅ |
| Every BST is balanced | ❌ |
| BST inorder is sorted | ✅ |
| Every complete tree is perfect | ❌ |
| Every perfect tree is complete | ✅ |
| Every full tree is complete | ❌ |
| Every heap is a complete tree | ✅ |
| Every complete tree is a heap | ❌ |
| Heap search is $O(\log n)$ | ❌ |
| Optimal build heap is $O(n)$ | ✅ |
| Skewed BST can have height $n-1$ | ✅ |
| Pre + In gives unique tree (distinct keys) | ✅ |
| Pre + Post always gives unique tree | ❌ |

### 🧠 Other useful topics
Red-Black (balancing), B/B+ (indexing), Threaded tree (null pointers for traversal), Huffman (greedy prefix codes), Trie (prefix search).

## 📝 18. Question Patterns

| Priority | Patterns |
|---|---|
| 🔴 **Very high** | Height/depth/edges · full/complete/perfect · leaf & internal counts · DFS traversals · construction · BST insertion, search, worst case · heap properties, insert/delete, build, array form, height, leaf indices · recursive C |
| 🟡 **High** | Terminology · level order · BST deletion · successor/predecessor · heap sort |
| 🟢 **Medium** | AVL rotations · Catalan counting |

## ⚡ 19. Final Revision Sheet

$$N_{max}=2^{h+1}-1\quad L_{max}=2^h\quad E=n-1\quad n_0=n_2+1$$

$$h_{max}=n-1\qquad h_{min}=\lceil\log_2(n+1)\rceil-1$$

- **BST:** left < root < right · inorder sorted · worst $O(n)$ · balanced $O(\log n)$
- **Heap:** $2i+1,\ 2i+2,\ \lfloor(i-1)/2\rfloor$ · $h=\lfloor\log_2 n\rfloor$ · build $O(n)$ · insert/delete $O(\log n)$ · search $O(n)$
- **Traversals:** LNR · NLR · LRN · BFS

## 🏆 20. Study Plan & Mastery Test

| Session | Study | Questions |
|---|---|---|
| 1 | Terminology, types, properties | 15 |
| 2 | Traversals, reconstruction, recursion | 20 |
| 3 | BST | 20 |
| 4 | Heaps, heap sort | 20 |
| 5 | Mixed PYQs + timed test | 20 |

**Total: 95** (suggested, not official). Galat questions bina solution dekhe reattempt karo.

- [ ] Identify full, complete, perfect trees
- [ ] Calculate height, depth, leaves, internal nodes
- [ ] Find all four traversals
- [ ] Construct from inorder + preorder
- [ ] Construct from inorder + postorder
- [ ] Dry-run recursive C and call stacks
- [ ] Build BST from insertion sequence
- [ ] BST search, insert, all delete cases
- [ ] Find predecessor and successor
- [ ] BST worst vs balanced complexity
- [ ] Heap insert/delete
- [ ] Bottom-up build heap
- [ ] Heap index and leaf-count problems
- [ ] Heap sort complexity and output
- [ ] Mixed GATE PYQs independently

---

<div align="center">

![Next](https://img.shields.io/badge/Next_Step-Solve_Tree_PYQs-ff6348?style=for-the-badge)

**Sirf padhna kaafi nahi: draw karo, simulate karo, output predict karo.** 🌳

</div>
