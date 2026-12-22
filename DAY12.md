<div align="center">

# 🚦 QUEUE: Complete Mastery Notes
### GATE CSE 2027 · DSA · Beginner → Advanced

![GATE](https://img.shields.io/badge/GATE-CSE_2027-blue?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Queue-success?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Zero_to_Advanced-orange?style=for-the-badge)

</div>

> Bhai, Queue ko itna strong karenge ki GATE mein circular queue, deque, priority queue, array/linked-list implementation, tracing, overflow/underflow ya complexity aaye, tum confidently solve kar sako.

## 🗺️ Roadmap

[Fundamentals](#-1-fundamentals) · [Array](#-2-array-implementation) · [Circular](#-3-circular-queue) · [Linked List](#-4-linked-list-queue) · [Types](#-5-types-of-queue) · [Applications](#-6-applications) · [Conversions](#-7-conversions) · [Traps](#-8-gate-traps--cheat-sheet) · [Practice](#-9-practice-test) · [Plan](#-10-study-plan--checklist)

---

## 🟦 1. Fundamentals

A **Queue** is a linear data structure that follows **FIFO** (First In, First Out), like a ticket counter.

```mermaid
flowchart LR
    D([Dequeue]):::out --- A[10 FRONT]:::f --- B[20]:::m --- C[30]:::m --- E[40 REAR]:::r --- I([Enqueue]):::in
    classDef f fill:#2563eb,color:#fff
    classDef r fill:#16a34a,color:#fff
    classDef m fill:#64748b,color:#fff
    classDef out fill:#dc2626,color:#fff
    classDef in fill:#f59e0b,color:#000
```

| Operation | Meaning | Time |
|---|---|---|
| `Enqueue(x)` | Insert at rear | 🟢 O(1) |
| `Dequeue()` | Remove from front | 🟢 O(1) |
| `Peek()` | Read front, no removal | 🟢 O(1) |
| `isEmpty()` | Is it empty? | 🟢 O(1) |
| `isFull()` | Is it full? (bounded) | 🟢 O(1) |

**Example:** `[10,20,30]` → `Enqueue(40)` → `[10,20,30,40]` → `Dequeue()` → `[20,30,40]` → `Peek()` = **20**

> [!WARNING]
> A naive array queue that shifts elements on every deletion has **O(n)** dequeue.

---

## 🟩 2. Array Implementation

```c
int Q[5];
int front = -1, rear = -1;   // -1 means empty

// Enqueue
if (rear == SIZE - 1) printf("Overflow");
else {
    if (front == -1) front = 0;
    Q[++rear] = x;
}

// Dequeue
if (front == -1) printf("Underflow");
else {
    x = Q[front];
    if (front == rear) front = rear = -1;   // last element
    else front++;
}
```

| Step | Array | front | rear |
|---|---|---|---|
| Enqueue 10, 20, 30 | `[10,20,30,_,_]` | 0 | 2 |
| Dequeue | `[_,20,30,_,_]` | 1 | 2 |
| Dequeue | `[_,_,30,_,_]` | 2 | 2 |

> [!IMPORTANT]
> Dequeue does **not** require shifting elements.

### ❌ False Overflow

Fill all 5 slots, then dequeue 3 times: `[_,_,_,40,50]`. Three slots are free, but `rear == SIZE-1` still reports overflow. **Fix: Circular Queue.**

---

## 🟪 3. Circular Queue

The last index connects back to the first.

$$\color{#8b5cf6}{\boxed{rear=(rear+1)\bmod N}}$$

For N = 5: `0→1→2→3→4→0`

### Conventions (always check the question)

| Convention | Initial | Empty | Full | Capacity |
|---|---|---|---|---|
| 🔵 One empty slot | `front=rear=0` | `front==rear` | `(rear+1)%N==front` | **N−1** |
| 🟢 Count variable | `front=0, rear=-1, count=0` | `count==0` | `count==N` | **N** |
| 🟠 `-1` sentinel | `front=rear=-1` | `front==-1` | `(rear+1)%N==front` | **N** |

```c
// Count convention
rear = (rear + 1) % N;  Q[rear] = x;  count++;        // Enqueue
x = Q[front];  front = (front + 1) % N;  count--;     // Dequeue
```

### 🔍 Dry Run (N = 5, one empty slot)

Here `front` points to the empty slot **before** the first element.

| # | Operation | Array `[0..4]` | front | rear |
|---|---|---|---|---|
| 1 | Enqueue 10 | `[_,10,_,_,_]` | 0 | 1 |
| 2 | Enqueue 20 | `[_,10,20,_,_]` | 0 | 2 |
| 3 | Enqueue 30 | `[_,10,20,30,_]` | 0 | 3 |
| 4 | Enqueue 40 | `[_,10,20,30,40]` | 0 | 4 |
| 5 | Dequeue → 10 | `[_,_,20,30,40]` | 1 | 4 |
| 6 | Dequeue → 20 | `[_,_,_,30,40]` | 2 | 4 |
| 7 | Enqueue 50 | `[50,_,_,30,40]` | 2 | 0 |
| 8 | Enqueue 60 | `[50,60,_,30,40]` | 2 | 1 |
| 9 | Enqueue 70 | 🔴 **Overflow** | 2 | 1 |

**Logical order:** `30 → 40 → 50 → 60`

> [!CAUTION]
> Physical array order can differ from FIFO order, and `rear` can be smaller than `front`.

---

## 🟧 4. Linked List Queue

`FRONT → [10] → [20] → [30] → NULL ← REAR`

```c
// Enqueue
newNode->data = x;
newNode->next = NULL;
if (rear == NULL) front = rear = newNode;
else { rear->next = newNode; rear = newNode; }

// Dequeue
if (front == NULL) printf("Underflow");
else {
    temp = front;
    front = front->next;
    if (front == NULL) rear = NULL;   // last node removed
    free(temp);
}
```

| Enqueue | Dequeue | Peek | Search | Space |
|---|---|---|---|---|
| O(1) | O(1) | O(1) | O(n) | O(n) |

> [!WARNING]
> Without a `REAR` pointer, insertion at the end takes **O(n)**.

---

## 🟥 5. Types of Queue

| Type | Idea | Example |
|---|---|---|
| Simple | Insert rear, delete front | Ticket counter |
| Circular | Reuses vacant slots with `%` | Circular buffer, CPU scheduling |
| Deque | Insert/delete at **both** ends | InsertFront/Rear, DeleteFront/Rear |
| Priority | Priority decides deletion | A=3, B=1, C=2 (smaller first): B → C → A |

- **Input-restricted deque:** insert at one end, delete at both.
- **Output-restricted deque:** insert at both ends, delete at one.

**Binary heap priority queue:**

| Insert | Peek | Delete | Build heap |
|---|---|---|---|
| O(log n) | O(1) | O(log n) | O(n) |

> [!NOTE]
> A priority queue is not necessarily FIFO. Ties need a stated rule.

---

## 🟦 6. Applications

### Breadth First Search

```mermaid
graph TD
    A((A)):::l0 --> B((B)):::l1
    A --> C((C)):::l1
    B --> D((D)):::l2
    B --> E((E)):::l2
    C --> F((F)):::l2
    classDef l0 fill:#dc2626,color:#fff
    classDef l1 fill:#2563eb,color:#fff
    classDef l2 fill:#16a34a,color:#fff
```

**Order:** `A → B → C → D → E → F`

```c
visited[start] = true;  enqueue(start);
while (!isEmpty()) {
    u = dequeue();
    for each neighbour v of u
        if (!visited[v]) { visited[v] = true; enqueue(v); }
}
```

**Time:** O(V+E) with adjacency lists. Finds shortest paths in **unweighted** graphs.

### Level Order Traversal

Tree with root 1, children 2 and 3, leaves 4, 5, 6, 7 gives `1 2 3 4 5 6 7`. Time **O(n)**, space **O(w)** (w = max width).

**Also used in:** CPU and printer scheduling, I/O buffering, network packets, producer-consumer.

---

## 🟩 7. Conversions

### Queue using Two Stacks
- **Enqueue:** push into `S1`.
- **Dequeue:** if `S2` is empty, move everything from `S1` to `S2`, then pop `S2`. If both are empty, underflow.

| Enqueue | Dequeue (amortized) | Dequeue (worst) |
|---|---|---|
| O(1) | O(1) | O(n) |

Each element is moved to `S2` at most once.

### Stack using Two Queues (costly push)
1. Insert into empty `Q2`.
2. Move all of `Q1` into `Q2`.
3. Swap `Q1` and `Q2`.

**Push:** O(n) · **Pop:** O(1)

---

## 🟨 8. GATE Traps & Cheat Sheet

| Feature | Stack | Queue |
|---|---|---|
| Principle | LIFO | FIFO |
| Insert / Delete | TOP / TOP | REAR / FRONT |
| Traversal | DFS | BFS |

```diff
+ FRONT need not be index 0 in a circular queue
+ One-empty-slot capacity is N-1
+ Count-based capacity is N
+ Two-stack queue: amortized O(1) dequeue
+ Deleting the last node: set REAR = NULL too
- Don't assume array order equals queue order
- Don't assume a priority queue is FIFO
- Don't assume dequeue shifts elements
```

**Question patterns:** operations · output tracing · front/rear updates · capacity · overflow/underflow · array indexing · pointer updates · complexity · stack-queue conversion · deque · priority queue · BFS · level order · variants

---

## 🟪 9. Practice Test

**Q1.** A queue follows?
A) LIFO B) FIFO C) FILO D) Random

**Q2.** Circular queue of size 8, one slot reserved. Max capacity?
A) 8 B) 7 C) 9 D) 6

**Q3.** Size 6, rear = 5. Next rear?
A) 5 B) 6 C) 0 D) 1

**Q4.** BFS uses?
A) Stack B) Queue C) Heap D) Hash table

**Q5.** Enqueue cost with FRONT and REAR pointers?
A) O(n) B) O(log n) C) O(1) D) O(n log n)

**Q6.** Queue 10,20,30: `dequeue()`, `enqueue(40)`, `peek()`?
A) 10 B) 20 C) 30 D) 40

**Q7.** Priority queue deletes by?
A) Insertion time B) Index C) Priority D) Random

**Q8.** Two-stack queue amortized dequeue?
A) O(n) B) O(log n) C) O(1) D) O(n²)

**Q9.** Insert at one end, delete at both?
A) Output restricted B) Input restricted C) Circular D) Priority

**Q10.** After deleting the only node?
A) Both NULL B) Both 0 C) Only FRONT NULL D) Only REAR NULL

<details>
<summary>✅ <b>Show answers</b></summary>

`1-B` `2-B` `3-C` `4-B` `5-C` `6-B` `7-C` `8-C` `9-B` `10-A`

</details>

---

## 🟧 10. Study Plan & Checklist

| Day | Target | Practice |
|---|---|---|
| 1 | Fundamentals, array implementation | 10 conceptual |
| 2 | Linear queue, overflow/underflow | 10 |
| 3 | Circular queue | 20 dry runs |
| 4 | Linked list | 10 |
| 5 | Deque, priority queue | 10 |
| 6 | Stack conversion, BFS | 10 |
| 7 | PYQs, mock, revision | 15 mixed + all PYQs |

- [ ] FIFO and all operations
- [ ] Array implementation
- [ ] False overflow
- [ ] Modulo indexing
- [ ] Circular queue conventions
- [ ] Circular dry runs
- [ ] Linked-list implementation
- [ ] Deque variants
- [ ] Priority queue and heap costs
- [ ] Queue using two stacks
- [ ] BFS and level order
- [ ] Output tracing

---

<div align="center">

### 🎯 Draw the queue, mark FRONT and REAR, and trace every operation.

</div>
