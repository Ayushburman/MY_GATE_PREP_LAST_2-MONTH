<div align="center">

# 🧱 STACKS — GATE CSE 2027 Master Notes

![GATE](https://img.shields.io/badge/GATE-CSE%202027-00e676?style=for-the-badge&labelColor=0d1117)
![Subject](https://img.shields.io/badge/Subject-Programming%20%26%20DS-2979ff?style=for-the-badge&labelColor=0d1117)
![Weight](https://img.shields.io/badge/Weight-~10%20Marks-ff9100?style=for-the-badge&labelColor=0d1117)
![Principle](https://img.shields.io/badge/Principle-LIFO-ff1744?style=for-the-badge&labelColor=0d1117)

```text
 ┌───────────────┐
 │   TOP  → 30   │  ← push / pop / peek happen ONLY here
 ├───────────────┤
 │          20   │
 ├───────────────┤
 │          10   │
 └───────────────┘
   Last In, First Out
```

</div>

> [!NOTE]
> Stacks sit inside **Programming and Data Structures** (unchanged for GATE 2027, IIT Madras) and average roughly **10 marks per paper**.
> A stack is a linear **Abstract Data Type** enforcing **LIFO**: every `push`, `pop` and `peek` happens at exactly one end, called **top**.

---

## 📑 Contents

| # | Section | Tag |
|:-:|---------|-----|
| 1 | [Implementations, Pointer Conventions & Complexity](#s1) | 🟢 Basics |
| 2 | [Stack Permutations & Catalan Numbers](#s2) | 🔵 Counting |
| 3 | [Expression Conversion & Evaluation](#s3) | 🟠 High-frequency |
| 4 | [Core Algorithmic Patterns & Cross-Subject Links](#s4) | 🟣 Advanced |
| 5 | [Worked PYQ Patterns & Exam Traps](#s5) | 🔴 Traps |

---

<a name="s1"></a>
## 🟢 1. Implementations, Pointer Conventions & Complexity

> [!WARNING]
> Exam questions often shift array indexing or `top` semantics by 1. **Always check the initialization before tracing code.**

### Pointer conventions

| Convention | Empty check | Full check (size `N`) | Push | Pop |
|:-----------|:-----------:|:---------------------:|:-----|:----|
| `top = -1` (standard, 0-indexed) | `top == -1` | `top == N - 1` | `A[++top] = x` | `return A[top--]` |
| `top = 0` (points to next free slot) | `top == 0` | `top == N` | `A[top++] = x` | `return A[--top]` |

### Linked list implementation

```diff
+ SLL stack: push = insertFirst, pop = deleteFirst (at HEAD)  ->  O(1) worst case
- SLL stack at TAIL: deleting the tail needs the second-last node -> O(n)
```

Using the tail only works if you upgrade to a **doubly linked list**.

### Dynamic array (doubling strategy)

- `push()` is $\color{red}{O(n)}$ worst case, only during a resize.
- `push()` is $\color{green}{O(1)}$ **amortized** over $n$ pushes.
- Total copy work: $1 + 2 + 4 + \dots + n \le 2n$.

### Two stacks in one array `A[0..N-1]`

```text
 top1 →                                   ← top2
 ┌────┬────┬────┬─────────  ─────────┬────┬────┬────┐
 │ S1 │ S1 │ S1 │       free        │ S2 │ S2 │ S2 │
 └────┴────┴────┴─────────  ─────────┴────┴────┴────┘
  0                                              N-1
```

- Stack 1 grows **rightward** from `top1 = -1`.
- Stack 2 grows **leftward** from `top2 = N`.
- **Overflow** happens exactly when `top1 + 1 == top2`. This gives zero wasted slots.

### Operation summary

| Operation | Static array / head-based SLL |
|-----------|:-----------------------------:|
| `push`, `pop`, `peek`, `isEmpty`, `isFull` | 🟢 $\Theta(1)$ worst case |
| random access, searching | 🔴 $\Theta(n)$ |

---

<a name="s2"></a>
## 🔵 2. Stack Permutations & Catalan Numbers

Push $1, 2, \dots, n$ in order onto one unbounded stack, interleaving pushes and pops arbitrarily. The number of distinct valid output permutations is the $n$-th **Catalan number**:

$$
\color{royalblue}{C_n = \frac{1}{n+1}\binom{2n}{n} = \frac{(2n)!}{(n+1)!\,n!}}
$$

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|:---:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $C_n$ | 1 | 1 | 2 | 5 | 14 | 42 | 132 |

### Knuth's validity criterion (the 3-1-2 avoidance rule)

> [!IMPORTANT]
> A permutation of $1 \dots n$ is a valid stack output **iff** there are no indices $a < b < c$ whose values appear as **largest, smallest, middle**.
> In other words, no $3\text{-}1\text{-}2$ pattern: some $k$ is output first, later a smaller $i$, and even later a value $j$ with $i < j < k$.

**Quick mental check:** when an element $x$ is popped, every smaller element still to its right in the output must appear in **strictly decreasing** order.

```diff
Example: 4, 5, 2, 3, 1
  After 4 is popped, the smaller elements remaining are 2, 3, 1.
- 2 comes before 3 (increasing) -> pattern 4-2-3 is 3-1-2 -> INVALID
```

### Bounded stack of capacity $k$

Even if a permutation avoids 3-1-2, it fails on a size-$k$ stack if the needed depth ever exceeds $k$.

- Track `pushed_so_far` = the largest value output so far (including the current one).
- Occupancy just before popping $x$ = `pushed_so_far` $-$ $p$, where $p$ is the number of elements already popped.
- Valid only if this stays $\le k$ at every step.

### Isomorphic counting problems (all equal $C_n$)

- 🟢 Valid sequences of $n$ pairs of balanced parentheses
- 🔵 Structurally distinct unlabeled binary trees (or BSTs on $n$ distinct keys) with $n$ nodes
- 🟠 Full binary trees with $n+1$ leaves
- 🟣 Ways to parenthesize a product of $n+1$ matrices

---

<a name="s3"></a>
## 🟠 3. Expression Conversion & Evaluation

> [!CAUTION]
> Operator precedence and associativity are the **single highest-frequency source of careless mistakes** in GATE.

### Precedence table

| Priority | Operators | Associativity | Equal precedence (Infix → Postfix) |
|:--------:|:---------:|:-------------:|:-----------------------------------|
| 🔴 1 (highest) | `^` | Right → Left | **Push** (do NOT pop) |
| 🟠 2 | `*`  `/`  `%` | Left → Right | Pop & output, then push |
| 🟢 3 (lowest) | `+`  `-` | Left → Right | Pop & output, then push |

### Infix → Postfix (Shunting Yard, scan L → R)

1. **Operand** → append directly to output.
2. **`(`** → push onto stack.
3. **`)`** → pop and output until `(` is popped and discarded.
4. **Operator `op`** → while the stack top has **higher** precedence than `op`, **or** equal precedence and `op` is left-associative, pop and output. Then push `op`.

### Infix → Prefix (the reversal trap)

1. Reverse the infix string and **swap** `(` with `)`.
2. Run the postfix algorithm with **flipped** equal-precedence rules:
   - Pop on equal precedence **only if** the operator is right-associative (`^`).
   - **Push** on equal precedence if it is left-associative (`+ - * /`).
3. **Reverse** the resulting string.

> [!TIP]
> Postfix is the **postorder** traversal and prefix is the **preorder** traversal of the expression tree. Neither needs parentheses.

### Evaluation rules

| Type | Scan | On binary operator `op` |
|:-----|:----:|:------------------------|
| 🔵 Postfix | L → R | pop `op2` (top), then `op1` (second top), push `op1 op op2` |
| 🟣 Prefix | R → L | pop `op1` (top), then `op2` (second top), push `op1 op op2` |

### Minimum stack size shortcut

For a valid postfix expression of binary operators, set `depth = 0`:

```diff
+ operand          -> depth + 1
- binary operator  -> depth - 1
```

The **maximum depth reached** is the exact minimum stack size required.

---

<a name="s4"></a>
## 🟣 4. Core Algorithmic Patterns & Cross-Subject Links

### 4.1 Queue and stack simulations

**Queue using 2 stacks** ($S_1$ inbox, $S_2$ outbox)

| Design | Enqueue | Dequeue |
|:-------|:-------:|:-------:|
| 🟢 **Amortized-optimal**: push to $S_1$; dequeue pops $S_2$, refilling from $S_1$ only if $S_2$ is empty | $O(1)$ | $O(1)$ amortized, $O(n)$ worst case for one call |
| 🔴 **Costly-enqueue**: move all to $S_2$, push `x` to $S_1$, move back | $\Theta(n)$ | $\Theta(1)$ worst case |

In the amortized design each element moves $S_1 \to S_2$ at most once (at most 2 pushes + 2 pops in total).

**Stack using 2 queues** ($Q_1, Q_2$)

- Either push is $\Theta(n)$ and pop is $\Theta(1)$, or push is $\Theta(1)$ and pop is $\Theta(n)$.
- A queue cannot reverse order without draining, so one operation is always linear in the standard schemes.

### 4.2 Constant-time minimum with $O(1)$ extra space

Maintain a single scalar `minEle`.

```diff
Push x:
+ if x >= minEle : push x as usual
- if x <  minEle : push (2*x - minEle), then set minEle = x
                   (the encoded value is strictly less than the new minimum)

Pop y:
+ if y >= minEle : actual popped value is y
- if y <  minEle : actual popped value is minEle,
                   restore previous min: minEle = 2*minEle - y
```

### 4.3 Monotonic stack patterns

All run in $O(n)$ time and $O(n)$ space, since each element enters and leaves at most once.

| Problem | Stack type | Key formula |
|:--------|:-----------|:------------|
| 🟢 **Next Greater Element** | monotonically **decreasing** (scan right → left, or store indices left → right) | pop while top $\le$ current |
| 🔵 **Stock Span** | previous-greater index $p$ | span $= i - p$ (or $i + 1$ if none) |
| 🟠 **Largest Rectangle in Histogram** | next smaller on both sides | $\max_i \big( h[i] \times (NSR[i] - NSL[i] - 1) \big)$ |

### 4.4 Recursion, runtime stack & cross-subject hooks

- **Activation record** (C / Compiler Design): every call pushes a frame holding actual parameters, return address, saved frame pointer (control link) and local variables.
- **Calls vs. depth**: never confuse them. `fib(n)` makes $\Theta(\phi^n)$ calls, but its maximum runtime stack depth is only $\Theta(n)$, because the left subtree unwinds before the right one expands.
- **Tail recursion optimization**: if the recursive call is the final action, the compiler reuses the current frame, cutting auxiliary stack space from $O(n)$ to $\color{green}{O(1)}$.

| Syllabus area | Where the LIFO invariant appears |
|:--------------|:---------------------------------|
| 🟢 Algorithms / DS | DFS and iterative tree traversals |
| 🔵 Theory of Computation | Pushdown Automata memory |
| 🟣 Compiler Design | Shift-reduce LR parsing stacks |

---

<a name="s5"></a>
## 🔴 5. Worked GATE PYQ Patterns & Exam Traps

### Problem 1: Intermediate stack state in postfix evaluation

Evaluate `8 2 3 ^ / 2 3 * + 5 1 * -` and find the **top two elements right after the first `*`**.

```text
Step                      Stack (bottom -> top)
push 8, 2, 3              [8, 2, 3]
apply ^   (2^3 = 8)       [8, 8]
apply /   (8/8  = 1)      [1]
push 2, 3                 [1, 2, 3]
apply *   (2*3  = 6)      [1, 6]     <-- first '*'
```

> [!TIP]
> ✅ **Answer:** top two elements (top first) are **6, 1**.
> Final value after `+ 5 1 * -` is **2**, and the minimum stack capacity needed is **3**.

### Problem 2: Recursive function defined on stacks

A function $f$ on stacks of integers satisfies $f(\varnothing) = 0$ and

$$
f(\text{push}(S, i)) = \max(f(S), 0) + i
$$

If $S$ holds `2, -3, 2, -1, 2` from **bottom to top**, find $f(S)$.

Unwind from the bottom to the top. This is **Kadane's maximum-suffix-sum recurrence**.

| Stack (bottom → top) | Computation | $f$ |
|:---------------------|:------------|:---:|
| `[2]` | $\max(0,0) + 2$ | 2 |
| `[2, -3]` | $\max(2,0) - 3$ | $\color{red}{-1}$ |
| `[2, -3, 2]` | $\max(-1,0) + 2$ | 2 |
| `[2, -3, 2, -1]` | $\max(2,0) - 1$ | 1 |
| `[2, -3, 2, -1, 2]` | $\max(1,0) + 2$ | $\color{green}{\mathbf{3}}$ |

> [!TIP]
> ✅ **Answer:** $f(S) = 3$

### 🚨 High-frequency trap checklist

- [ ] 🔴 **Operand order on `-` and `/`**: in postfix, the first popped item is the **right** operand (`op2`). Swapping them flips signs or fractions.
- [ ] 🟠 **Right-associative `^`**: $2^{3^2} = 2^9 = \mathbf{512}$, not $(2^3)^2 = 64$.
- [ ] 🟡 **Infix → prefix equal precedence**: forgetting to flip the pop/push rule in the reversed pass breaks expressions like `a - b - c`.
- [ ] 🔵 **Stack listing order**: check whether a problem lists contents **bottom-to-top** or **top-to-bottom** before tracing.
- [ ] 🟣 **Pointer convention**: confirm `top = -1` vs `top = 0` before reading any push/pop code.

---

## ⚡ One-page cheat sheet

```diff
+ LIFO, all ops at top, Θ(1) for array / head-SLL stacks
+ Valid stack permutations of n = Catalan C_n  (avoid 3-1-2)
+ Min stack size for postfix = max running depth (+1 operand, -1 operator)
+ Two stacks, one array: overflow when top1 + 1 == top2
+ Queue via 2 stacks: O(1) amortized, O(n) worst-case single dequeue
- Never equate total recursive calls with stack depth
- ^ is right-associative; - and / are order-sensitive
```

<div align="center">

📺 *Lecture companion:* **Master Data Structures: Stack and Queue (Part 02) for GATE CSE 2027**

![Made for](https://img.shields.io/badge/Made%20for-GATE%20CSE%202027-00e676?style=flat-square&labelColor=0d1117)

</div>
>>>>>>qq
>qqqqqqq
qqqqqqq
qqqqq
qqqq
qqq
q
q
