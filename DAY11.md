<div align="center">

# 🔁 GATE CSE 2027 — Complete Recursion Mastery Notes

![GATE](https://img.shields.io/badge/GATE_CSE-2027-6f42c1?style=for-the-badge)
![Topic](https://img.shields.io/badge/TOPIC-RECURSION-0969da?style=for-the-badge)
![Language](https://img.shields.io/badge/LANGUAGE-C-555555?style=for-the-badge&logo=c)
![Level](https://img.shields.io/badge/BEGINNER_→_GATE_ADVANCED-2ea44f?style=for-the-badge)

`$ ./recursion --mode=gate --trace=every_call`

</div>

Bhai, recursion ko aise master karenge ki exam mein chahe 2 recursive calls hon, `static` variable ho, nested recursion ho, ya function infinite loop mein ja raha ho — tu systematically solve kar sake.

> [!IMPORTANT]
> **Recursion difficult nahi hai. Recursive calls ko ek saath imagine karna difficult hai.**
> Hum har call ko separately dekhenge, uska stack banayenge aur return hone par values calculate karenge.

## 🧭 Contents

| Part | Topic |
|---|---|
| 🟢 | [A — Recursion from Zero](#-part-a--recursion-from-zero) |
| 🔵 | [B — Output Tracing Mastery](#-part-b--output-tracing-mastery) |
| 🟣 | [C — Types and Patterns](#-part-c--types-and-patterns) |
| 🟠 | [D — C Traps and Data Structures](#-part-d--c-traps-and-data-structures) |
| 🟡 | [E — Recursion and Mathematics](#-part-e--recursion-and-mathematics) |
| 🔴 | [F — Advanced GATE Traps](#-part-f--advanced-gate-traps) |
| 🟤 | [G — Worked Examples](#-part-g--worked-examples) |
| ⚫ | [H — Exam Protocol](#-part-h--exam-protocol) |
| ⚪ | [I — Practice and Revision](#-part-i--practice-and-revision) |

## 1. GATE mein recursion ka scope

GATE 2027 ke official CS syllabus mein Recursion explicitly **Programming and Data Structures** ke andar included hai. Isliye ise optional ya low-priority topic samajhkar skip mat karna.

| Year | Recursion question pattern |
|:-:|---|
| 2026 | Nested recursion, range-based recursion, linked-list recursion |
| 2025 | Array recursion, consecutive elements / runs counting |
| 2024 | Recursive input-output tracing |
| 2023 | Binary tree recursion and subtree sums |
| 2021 | Subtraction-based recursion, multiple recursive calls |
| 2020 | Static variables in recursion |
| 2019 | Binary conversion recursion |
| 2018 | Number of calls and number of prints |
| 2017 | Mutual recursion, termination analysis |

**Target:** Concepts + code trace + return values + output + complexity + termination. Kisi ek pattern par dependent nahi rehna.

## 2. Complete learning roadmap

```mermaid
flowchart TD
    A[1 Foundation] --> B[2 Execution mechanism] --> C[3 Output tracing] --> D[4 Recursion patterns]
    D --> E[5 C traps] --> F[6 Math analysis] --> G[7 GATE applications] --> H[8 Exam mastery]
    classDef g fill:#2ea44f,color:#fff
    classDef b fill:#0969da,color:#fff
    classDef p fill:#8250df,color:#fff
    classDef r fill:#cf222e,color:#fff
    class A,B g
    class C,D b
    class E,F p
    class G,H r
```

| # | Stage | Covers |
|:-:|---|---|
| 1 | Foundation | Intuition, base case, recursive case, termination |
| 2 | Execution mechanism | Call stack, activation records, LIFO, local/static/global |
| 3 | Output tracing | Print before/after call, returns, nested calls |
| 4 | Patterns | Linear, binary, multiple, mutual, indirect, nested, tail |
| 5 | C traps | `n--`, `--n`, pointers, arrays, scope, side effects |
| 6 | Math analysis | Recursion trees, call counts, time and auxiliary space |
| 7 | Applications | Linked lists, trees, binary conversion, GCD, termination |
| 8 | Exam mastery | PYQs, mixed questions, timed tests, error elimination |

---

## 🟢 Part A — Recursion from Zero

### 3. What exactly is recursion?

A function **calls itself** to solve a **smaller version** of the same problem. Count 5 to 1:

```c
/* Iterative */
for (int i = 5; i >= 1; i--)
    printf("%d ", i);

/* Recursive */
void count(int n)
{
    if (n == 0)
        return;
    printf("%d ", n);
    count(n - 1);
}
```

`count(5);` → **Output:** `5 4 3 2 1`

```mermaid
flowchart TD
    a["count(5)"] --> b["count(4)"] --> c["count(3)"] --> d["count(2)"] --> e["count(1)"] --> f["count(0) — BASE CASE"]
    classDef call fill:#0969da,color:#fff
    classDef base fill:#cf222e,color:#fff
    class a,b,c,d,e call
    class f base
```

First the calls go deeper, then they return. Each call receives a smaller value.

### 4. Three compulsory components

| | Component | Meaning | Code |
|:-:|---|---|---|
| 🛑 | **Base case** | Stops further calls | `if (n == 0) return;` |
| 🔁 | **Recursive call** | Function calls itself | `count(n - 1);` |
| 📉 | **Progress** | Every call moves toward the base case | `n` → `n - 1` |

Without a reachable base case, recursion may continue until **stack overflow**. `count(n + 1)` with base `n == 0` moves *away* from the base for positive inputs.

> [!WARNING]
> **GATE trick:** A function can have a base case and still fail to terminate if the call never reaches it.

```math
\boxed{\text{Recursion}=\text{Base Case}+\text{Smaller Problem}+\text{Return}}
```

### 5. The call stack — MOST IMPORTANT ⭐

Every call creates an **activation record (stack frame)** holding parameters, local automatic variables, return address and other resume information. A recursive call **pushes** a frame; finishing **pops** it. This is **LIFO** (Last In, First Out).

```c
void fun(int n)
{
    if (n == 0)
        return;
    printf("%d ", n);
    fun(n - 1);
}
int main() { fun(3); }
```

| Stack position | Frame | Status |
|---|---|---|
| 🔴 TOP | `fun(0)` | Base case, returns first |
| 🟠 | `fun(1)` | Waiting for `fun(0)` |
| 🟡 | `fun(2)` | Waiting for `fun(1)` |
| 🟢 BOTTOM | `fun(3)` | Waiting for `fun(2)`, finishes last |

> [!TIP]
> Two directions yaad rakho: **downward = calls**, **upward = returns**. Yahi print-output questions solve karega.

### 6. Local vs static vs global — big GATE trap

**A. Normal local:** each call gets its **own copy**.

```c
void fun(int n)
{
    int x = n;
    if (n == 0)
        return;
    x++;
    fun(n - 1);
    printf("%d ", x);
}
```

| Call | Its own `x` |
|---|:-:|
| `fun(3)` | 4 |
| `fun(2)` | 3 |
| `fun(1)` | 2 |
| `fun(0)` | 0 (returns before using it) |

**Output:** `2 3 4`

**B. Static:** initialized once, **shared** by all calls.

```c
void fun(int n)
{
    static int x = 0;
    if (n == 0)
        return;
    x++;
    fun(n - 1);
    printf("%d ", x);
}
```

For `fun(3)`, shared `x` goes 1 → 2 → 3 on the way down, stays 3 at `fun(0)`, and every return prints 3. **Output:** `3 3 3`

**C. Global:** same sharing principle.

| Variable type | Separate copy per call? |
|---|:-:|
| Normal local | ✅ Yes |
| Function parameter | ✅ Yes |
| Static local | ❌ No |
| Global | ❌ No |

> [!TIP]
> **Memory trick:** `LOCAL = individual`, `STATIC / GLOBAL = shared`

---

## 🔵 Part B — Output Tracing Mastery

### 7. The three print patterns

<table>
<tr><th>⬇️ Before call</th><th>⬆️ After call</th><th>↕️ Both sides</th></tr>
<tr><td>

```c
printf("%d ", n);
fun(n - 1);
```

</td><td>

```c
fun(n - 1);
printf("%d ", n);
```

</td><td>

```c
printf("%d ", n);
fun(n - 1);
printf("%d ", n);
```

</td></tr>
<tr><td align="center"><b>3 2 1</b></td><td align="center"><b>1 2 3</b></td><td align="center"><b>3 2 1 1 2 3</b></td></tr>
</table>

Sab mein base case `if (n == 0) return;` aur call `fun(3)` hai.

```mermaid
flowchart LR
    a["PRINT 3 ↓"] --> b["PRINT 2 ↓"] --> c["PRINT 1 ↓"] --> d["fun(0) BASE"] --> e["PRINT 1 ↑"] --> f["PRINT 2 ↑"] --> g["PRINT 3 ↑"]
    classDef down fill:#0969da,color:#fff
    classDef base fill:#cf222e,color:#fff
    classDef up fill:#2ea44f,color:#fff
    class a,b,c down
    class d base
    class e,f,g up
```

### 8. Return value vs printing — never confuse them

```c
int fun(int n)
{
    if (n == 0)
        return 0;
    return n + fun(n - 1);
}
printf("%d", fun(3));
```

```math
f(3)=3+f(2),\quad f(2)=2+f(1),\quad f(1)=1+f(0),\quad f(0)=0
```

Upward: `f(1) = 1`, `f(2) = 3`, `f(3) = 6`. **Answer:** $\color{green}{\textsf{6}}$

> [!NOTE]
> `printf()` **displays** something. `return` **sends** something back to the caller.

### 9. Pending operations

```c
int fun(int n)
{
    if (n == 0)
        return 1;
    return n * fun(n - 1);
}
```

| Active call | Pending | Return value |
|---|:-:|---|
| `fun(4)` | 4 × ? | 4 × 6 = **24** |
| `fun(3)` | 3 × ? | 3 × 2 = 6 |
| `fun(2)` | 2 × ? | 2 × 1 = 2 |
| `fun(1)` | 1 × ? | 1 × 1 = 1 |
| `fun(0)` | — | 1 |

This is factorial:

```math
\boxed{n!=n\times(n-1)!}
```

> [!TIP]
> `return n * fun(n-1)` dikhe to har stack frame ke saath pending multiplication likho. Sab kuch mentally mat karo.

---

## 🟣 Part C — Types and Patterns

### 10. Linear recursion — one call

```c
int fun(int n)
{
    if (n == 0)
        return 0;
    return n + fun(n - 1);
}
```

`fun(4) → fun(3) → fun(2) → fun(1) → fun(0)` forms a **chain**. Depth is easy to find; time is commonly linear when each level does constant work. *Examples:* factorial, sum of first n integers, digit count.

### 11. Binary recursion — two calls

```c
int fun(int n)
{
    if (n <= 0)
        return 1;
    return fun(n - 1) + fun(n - 1);
}
```

```mermaid
flowchart TD
    a["fun(2)"] --> b["fun(1)"]
    a --> c["fun(1)"]
    b --> d["fun(0) = 1"]
    b --> e["fun(0) = 1"]
    c --> f["fun(0) = 1"]
    c --> g["fun(0) = 1"]
    classDef call fill:#8250df,color:#fff
    classDef base fill:#2ea44f,color:#fff
    class a,b,c call
    class d,e,f,g base
```

`f(0)=1`, `f(1)=2`, `f(2)=4`. Teen alag quantities hain:

| 🟢 Return value | 🔵 Total calls | 🔴 Max active depth |
|:-:|:-:|:-:|
| **4** | 1 + 2 + 4 = **7** | **3** frames |

### 12. Multiple recursion — more than two calls

```c
int fun(int n)
{
    if (n <= 0)
        return 1;
    return fun(n-1) + fun(n-2) + fun(n-3);
}
```

> [!IMPORTANT]
> Don't automatically call it Θ(3ⁿ). O(3ⁿ) may be a loose upper bound; the actual recurrence and base cases decide growth.

### 13. Tree recursion — Fibonacci

```c
int fib(int n)
{
    if (n <= 1)
        return n;
    return fib(n-1) + fib(n-2);
}
```

```math
F(n)=F(n-1)+F(n-2),\qquad F(0)=0,\ F(1)=1
```

```text
                 fib(5)
                /      \
            fib(4)     fib(3)
             / \        / \
        fib(3) fib(2) fib(2) fib(1)
          ...
```

Same subproblems (jaise `fib(3)`) repeat hote hain, so naive Fibonacci is **exponential** in time. **Memoization** stores earlier answers.

### 14. Mutual recursion

```c
void A(int n) { if (n <= 0) return; printf("A "); B(n - 1); }
void B(int n) { if (n <= 0) return; printf("B "); A(n - 1); }
```

`A(3)` → `A(3) → B(2) → A(1) → B(0)` → **Output:** `A B A`

Sirf self-call mat dhoondo; different function names bhi recursion bana sakte hain.

### 15. Indirect and nested recursion

**Indirect:** `A() → B() → C() → A()`

**Nested:** a recursive call inside another call's argument.

```c
int fun(int n)
{
    if (n <= 1)
        return 1;
    return fun(fun(n - 1));
}
```

1. Evaluate the **inner** call first.
2. Take its return value.
3. Pass it to the outer call.
4. Repeat until the base case.

Nested calls ka termination pattern `n-1` recursion jitna obvious nahi hota.

### 16. Tail vs non-tail recursion

```c
/* Tail: recursive call is the last operation */
int fact(int n, int ans)
{
    if (n == 0) return ans;
    return fact(n - 1, ans * n);
}

/* Non-tail: multiplication is pending */
int fact(int n)
{
    if (n == 0) return 1;
    return n * fact(n - 1);
}
```

| Feature | Tail | Non-tail |
|---|:-:|:-:|
| Work after call | No | Yes |
| Pending operations | Generally none | May be many |
| Convert to loop | Easily | May need extra state |
| Stack without optimization | O(n) | O(n) |

> [!CAUTION]
> Tail recursion does **not** automatically mean O(1) stack space in C. Unless optimization is stated, assume every call uses a frame.

---

## 🟠 Part D — C Traps and Data Structures

### 17. `n-1` vs `--n` vs `n--`

| Expression | Value passed | Effect on caller's `n` |
|---|---|---|
| `fun(n-1)` | old n − 1 | 🟢 No modification |
| `fun(--n)` | decremented n | 🔵 Decrement **first** |
| `fun(n--)` | old n | 🔴 Decrement after taking old value |

With `int n = 5;`: `fun(--n)` receives **4**; `fun(n--)` receives **5** and caller's `n` becomes 4.

```c
int foo(int val)
{
    int x = 0;
    while (val > 0)
    {
        x += foo(val--);   /* never terminates for val > 0 */
    }
    return val;
}
```

For `foo(3)`: `val--` passes **3** again, every deeper call gets 3, so recursion never gets smaller.

```c
x += foo(--val);       /* ✅ terminates: smaller value passed, loop advances */
x += foo(val - 1);     /* ❌ val never changes, so the while loop is infinite */
```

> [!CAUTION]
> ✏️ **Correction:** `foo(val - 1)` alone does **not** fix this loop. Callee ko chhota value milta hai, par caller ka `val` change nahi hota.

> [!TIP]
> `n--` = caller decreases, callee gets **old** value. `n-1` = callee gets **smaller** value, caller unchanged.

### 18. Recursion with arrays

```c
int sum(int A[], int n)
{
    if (n == 0)
        return 0;
    return A[0] + sum(A + 1, n - 1);
}
```

For `A = {10, 20, 30, 40}`:

```mermaid
flowchart LR
    a["A+0 : 10"] --> b["A+1 : 20"] --> c["A+2 : 30"] --> d["A+3 : 40"] --> e["A+4 : n=0"]
    classDef el fill:#0969da,color:#fff
    classDef end_ fill:#cf222e,color:#fff
    class a,b,c,d el
    class e end_
```

Return: 10+20+30+40 = **100**

**Pointer rules:** `A+1` is the next element, `A+2` skips two, `A[i]` means `*(A+i)`, and passing an array effectively passes a pointer to its first element.

| Code | What it does |
|---|---|
| `fun(A+1, n-1)` | Move forward |
| `fun(A, n-1)` | Reduce logical size; pointer unchanged |
| `fun(A, n-2)` | Reduce size by two |
| `A[0] + fun(A+1, n-1)` | Accumulate sum |
| `fun(A+1, n-1)` with comparison | Process adjacent elements |

```c
/* Counts adjacent positions where values differ */
int foo(int A[], int n)
{
    if (n <= 1)
        return 0;
    if (A[0] != A[1])
        return 1 + foo(A+1, n-1);
    return foo(A+1, n-1);
}
```

Naya array nahi banta; sirf pointer aage badhta hai.

### 19. Linked lists

```c
int length(struct node *p)
{
    if (p == NULL)
        return 0;
    return 1 + length(p->next);
}
```

`10 → 20 → 30 → 40 → NULL`: calls go down to `length(NULL) = 0`, then return 1, 2, 3, **4**. GATE may ask length, sum, node count or output order.

### 20. Binary trees

```c
int count(node *p)
{
    if (p == NULL) return 0;
    return 1 + count(p->left) + count(p->right);
}

int sum(node *p)
{
    if (p == NULL) return 0;
    return p->val + sum(p->left) + sum(p->right);
}
```

```mermaid
flowchart TD
    a((10)) --> b((5))
    a --> c((20))
    b --> d((2))
    b --> e((7))
    classDef n fill:#2ea44f,color:#fff
    class a,b,c,d,e n
```

Node count = **5**

| Function logic | Meaning |
|---|---|
| `1 + left + right` | Number of nodes |
| `value + left + right` | Sum of nodes |
| `max(left, right) + 1` | Height (depends on convention) |

| Traversal | Order |
|---|---|
| 🟢 Preorder | Root, Left, Right |
| 🔵 Inorder | Left, Root, Right |
| 🟣 Postorder | Left, Right, Root |

Print placement determines the traversal order.

---

## 🟡 Part E — Recursion and Mathematics

### 21. Recursive function vs recursion tree vs call stack

| Concept | What it tells you |
|---|---|
| Recursive function | Program's logic |
| Recursion tree | **All** calls made |
| Call stack | Calls **currently active** |

For `fun(2)` with two `fun(n-1)` calls: 🔵 total calls **7**, 🔴 max depth **3**, 🟢 leaf calls **4**.

### 22. Time complexity

Do sawaal poochho: **kitne recursive calls?** aur **har call kitna kaam?** Phir recurrence banao.

| Pattern | Code shape | Recurrence | Time | Depth |
|---|---|---|:-:|:-:|
| One call, n−1 | `fun(n-1);` | T(n−1)+O(1) | O(n) | O(n) |
| One call, n/2 | `fun(n/2);` | T(n/2)+O(1) | O(log n) | O(log n) |
| Two calls, n−1 | `fun(n-1); fun(n-1);` | 2T(n−1)+O(1) | O(2ⁿ) | O(n) |
| Two calls, n/2 | `fun(n/2); fun(n/2);` | 2T(n/2)+O(1) | O(n) | O(log n) |
| Merge sort type | two halves + O(n) work | 2T(n/2)+O(n) | O(n log n) | O(log n) |

`n/2` wala example: `1024 → 512 → 256 → 128 → ... → 1`

### 23. Complexity master table

Constant work per call unless stated; n ≥ 2.

| Recurrence | Time | Max depth |
|---|:-:|:-:|
| T(n)=T(n−1)+1 | 🟢 O(n) | O(n) |
| T(n)=T(n−2)+1 | 🟢 O(n) | O(n) |
| T(n)=T(n/2)+1 | 🔵 O(log n) | O(log n) |
| T(n)=2T(n−1)+1 | 🔴 O(2ⁿ) | O(n) |
| T(n)=2T(n/2)+1 | 🟢 O(n) | O(log n) |
| T(n)=2T(n/2)+n | 🟡 O(n log n) | O(log n) |
| T(n)=T(n−1)+n | 🟠 O(n²) | O(n) |
| Fibonacci | 🔴 O(φⁿ) | O(n) |

```math
\phi=\frac{1+\sqrt5}{2}\approx1.618
```

> [!WARNING]
> Time = **total** work. Stack space = **maximum simultaneously active** calls. `fun(n-1); fun(n-1);` sequentially chalte hain: time exponential, depth linear. Kabhi O(2ⁿ) stack space mat likhna sirf isliye ki 2ⁿ calls hain.

### 24. Number of calls — formulas

Count every invocation, including the first and base calls.

**A. One call on n−1,** C(0)=1:

```math
C(n)=C(n-1)+1\ \Rightarrow\ \boxed{C(n)=n+1}
```

**B. Two calls on n−1,** C(0)=1:

```math
C(n)=2C(n-1)+1\ \Rightarrow\ \boxed{C(n)=2^{n+1}-1}
```

Check: C(2) = 1+2+4 = 7

**C. Fibonacci,** C(0)=C(1)=1, F(0)=0, F(1)=1:

```math
C(n)=C(n-1)+C(n-2)+1\ \Rightarrow\ \boxed{C(n)=2F(n+1)-1}
```

For `fib(5)`: 2 × 8 − 1 = **15 calls**, not 5.

**D. Tower of Hanoi moves,** M(0)=0:

```math
M(n)=2M(n-1)+1\ \Rightarrow\ \boxed{M(n)=2^n-1}
```

6 disks → **63** moves. Max call depth ∝ n.

### 25. Master theorem

```math
T(n)=aT(n/b)+f(n),\qquad p=\log_b a
```

`a` = subproblems, `b` = size reduction factor, `f(n)` = outside work. Compare f(n) with nᵖ.

| Case | Condition | Complexity |
|:-:|---|---|
| 🟢 1 | f(n) = O(n^(p−ε)) | Θ(nᵖ) |
| 🔵 2 | f(n) = Θ(nᵖ logᵏ n), k ≥ 0 | Θ(nᵖ log^(k+1) n) |
| 🔴 3 | f(n) = Ω(n^(p+ε)) + regularity condition | Θ(f(n)) |

| Example | p | Case | Answer |
|---|:-:|:-:|:-:|
| T(n)=2T(n/2)+n | 1 | 2 | **Θ(n log n)** |
| T(n)=4T(n/2)+n | 2 | 1 | **Θ(n²)** |
| T(n)=2T(n/2)+n² | 1 | 3 | **Θ(n²)** |

> [!NOTE]
> Master theorem sirf divide-and-conquer form ke liye hai. `T(n)=T(n-1)+n` par force mat karo.

---

## 🔴 Part F — Advanced GATE Traps

### 26. Termination analysis

```c
int fun(int n)
{
    if (n == 0)
        return 0;
    return fun(n-2);
}
```

| Input | Path | Result |
|:-:|---|:-:|
| 4 | 4 → 2 → 0 | ✅ Terminates |
| 5 | 5 → 3 → 1 → −1 → −3 → ... | ❌ Does not |

Better base case for nonnegative inputs: `if (n <= 0) return 0;`

> [!IMPORTANT]
> **A base case must be reachable for the inputs under consideration.**

**Formal technique:** find a measure that is (1) bounded below and (2) strictly decreasing on every recursive path: `n` for `n-1`, positive `n` for `n/2`, remaining array length, unprocessed nodes of a finite list.

### 27. Two variables

```c
int fun(int x, int y)
{
    if (x <= 0 && y <= 0) return 0;
    if (x > 0) return fun(x-1, y);
    return fun(x, y-1);
}
```

| Call | 1 | 2 | 3 | 4 | 5 |
|---|:-:|:-:|:-:|:-:|:-:|
| x | 2 | 1 | 0 | 0 | 0 |
| y | 2 | 2 | 2 | 1 | 0 |

Exact branch condition follow karo; dono variables randomly mat badlo.

### 28. Modulo and division

```c
void convert(int n)
{
    if (n == 0) return;
    convert(n/2);
    printf("%d", n%2);
}
```

`convert(13)`:

| n | 13 | 6 | 3 | 1 | 0 |
|---|:-:|:-:|:-:|:-:|:-:|
| n/2 | 6 | 3 | 1 | 0 | base |
| n%2 | 1 | 0 | 1 | 1 | — |

**Output:** `1101` (13 in binary)

| Structure | Main idea |
|---|---|
| `fun(n/2); print(n%2)` | Binary, MSB first |
| `print(n%2); fun(n/2)` | Binary bits, LSB first |
| `fun(n/10)` | Process decimal digits |
| `n%10 + fun(n/10)` | Digit sum |
| `fun(n/2)` | Repeated halving |

### 29. Static variable with return values

```c
int fun(int n)
{
    static int x = 0;
    if (n <= 0) return 0;
    x++;
    int r = fun(n-1);
    return r + x;
}
```

| Stage | Shared `x` | Returned |
|---|:-:|:-:|
| `fun(3)` | 1 | waiting |
| `fun(2)` | 2 | waiting |
| `fun(1)` | 3 | waiting |
| `fun(0)` | 3 | 0 |
| back in `fun(1)` | 3 | 0 + 3 = 3 |
| back in `fun(2)` | 3 | 3 + 3 = 6 |
| back in `fun(3)` | 3 | 6 + 3 = **9** |

### 30. Evaluation-order trap

```c
return fun(n-1) + fun(n-2);
```

> [!CAUTION]
> C mein `+` ka left operand pehle evaluate hoga, ye **guaranteed nahi** hai. Shared variables ya `printf` ho to output order unique na bhi ho. Sequencing chahiye to separate statements use karo.

### 31. Activation trees

```c
int main() { f1(); f2(2); f3(); }
int f1() { return 1; }
int f2(int n)
{
    f3();
    if (n == 1) return f1();
    return n * f2(n-1);
}
int f3() { return 5; }
```

```mermaid
flowchart TD
    m[main] --> a[f1]
    m --> b["f2(2)"]
    m --> c[f3]
    b --> d[f3]
    b --> e["f2(1)"]
    e --> f[f3]
    e --> g[f1]
    classDef root fill:#cf222e,color:#fff
    classDef rec fill:#8250df,color:#fff
    classDef leaf fill:#0969da,color:#fff
    class m root
    class b,e rec
    class a,c,d,f,g leaf
```

Non-recursive calls aur repeated calls bhi activation tree mein sahi jagah par dikhne chahiye. Recursion tree sirf recursive subproblems dikhata hai.

### 32. Question pattern checklist

| Priority | Question type | Must know |
|:-:|---|---|
| 1 | Output prediction | Print before/after calls |
| 2 | Return value | Substitute backwards |
| 3 | Call counting | Count every invocation |
| 4 | Recursion depth | Maximum active calls |
| 5 | Static variables | Shared state |
| 6 | Global variables | Shared state |
| 7 | Mutual recursion | Function-to-function tracing |
| 8 | Termination | Progress and base case |
| 9 | `n--` vs `n-1` | C argument evaluation |
| 10 | Multiple calls | Recursion tree |
| 11 | Nested recursion | Inner calls first |
| 12 | Arrays and pointers | Pointer movement |
| 13 | Linked lists | `next` recursion |
| 14 | Binary trees | Pre/in/postorder |
| 15 | Division and modulo | Binary and digits |
| 16 | Two variables | Conditional branches |
| 17 | Complexity | Recurrences |
| 18 | Activation trees | Call relationships |

*Ye practical coverage framework hai, 18 official syllabus headings nahi.*

---

## 🟤 Part G — Worked Examples

### Example 1: Nested recursion (advanced)

```c
int bar(int n)
{
    if (n == 1) return 0;
    return 1 + bar(n/2);
}

int foo(int n)
{
    if (n == 1) return 1;
    return 1 + foo(bar(n));
}
```

**Smallest positive n with `foo(n) = 5`?** (GATE 2026-style pattern)

`bar(n)` counts halvings to reach 1, so `bar(n) = ⌊log₂ n⌋`. Work backward:

| foo(x) | 1 | 2 | 3 | 4 | 5 |
|---|:-:|:-:|:-:|:-:|:-:|
| Smallest x | 1 | 2 | 4 | 16 | 65536 |

**Answer:** $\color{green}{\textsf{65536}}$

> [!TIP]
> Nested recursion mein har function ka **transformation** samjho; huge call tree expand mat karo.

### Example 2: Array recursion

```c
int foo(int A[], int n)
{
    if (n == 0) return 0;
    if (n == 1) return 1;
    if (A[0] != A[1])
        return 1 + foo(A+1, n-1);
    return foo(A+1, n-1);
}
```

Array: `0 1 2 2 2 0 0 1 1` (n = 9)

| Pair | 0,1 | 1,2 | 2,2 | 2,2 | 2,0 | 0,0 | 0,1 | 1,1 | Base n=1 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Adds | 1 | 1 | 0 | 0 | 1 | 0 | 1 | 0 | **1** |

**Answer:** $\color{green}{\textsf{5}}$

> [!CAUTION]
> ✏️ **Correction:** original notes mein answer 4 tha. Base case `n == 1` **1** return karta hai, isliye function runs count karta hai: `[0] [1] [2 2 2] [0 0] [1 1]` = **5**.

### Example 3: Recursive subtraction

```c
int fun(int x, int y)
{
    if (x == 1 || y == 1) return 1;
    if (x == y) return x;
    if (x > y) return fun(x-y, y);
    return fun(x, y-x);
}
```

`fun(15, 255)`: (15,255) → (15,240) → (15,225) → ... → (15,30) → (15,15)

**Answer:** $\color{green}{\textsf{15}}$ (repeated subtraction se GCD)

---

## ⚫ Part H — Exam Protocol

### 33. The 7-step RECURSION method

| Step | Action |
|:-:|---|
| 🔴 **R** | **Read** the base condition |
| 🟠 **E** | **Examine** recursive arguments (decrease, halve, conditional) |
| 🟡 **C** | **Create** a call table |
| 🟢 **U** | **Understand** pending operations (`+`, `*`, `printf`) |
| 🔵 **R** | **Record** static/global variables separately |
| 🟣 **S** | **Substitute** returns from base case upward |
| ⚫ **ION** | **Inspect** output order, call count, complexity, termination |

**Scratchpad template:**

| Call # | Arguments | Shared variable | Action |
|:-:|---|:-:|---|
| 1 | `fun(4)` | 0 | Call |
| 2 | `fun(3)` | 0 | Call |
| 3 | `fun(2)` | 0 | Call |
| 4 | `fun(1)` | 0 | Call |
| 5 | `fun(0)` | 0 | Base case |

> [!IMPORTANT]
> First call se final answer tak mentally jump mat karo.

---

## ⚪ Part I — Practice and Revision

### 34. Practice targets

| Practice stage | Target |
|---|:-:|
| Basic tracing | 15 |
| Return value | 10 |
| Stack and call count | 10 |
| Multiple recursion | 10 |
| Static/global | 10 |
| Mutual/nested | 10 |
| Arrays, pointers, linked lists | 15 |
| Binary trees | 10 |
| Termination and complexity | 15 |
| GATE PYQs | All available, 2007–2026 |

About 100–115 questions including PYQs. Catalogues classify differently (one lists 14 questions for 2017–2026, another 22 from 2007 onward), so practise both sessions and older papers.

| Stage | Sessions | Focus |
|---|:-:|---|
| 🟢 1 Foundation | 2 | Base cases, stack, prints, returns, locals |
| 🔵 2 Patterns | 2 | Multiple, mutual, nested, static |
| 🟣 3 C and data structures | 2 | Arrays, pointers, lists, trees, `n--`, termination |
| 🟠 4 Complexity | 1–2 | Call counting, trees, time and space |
| 🔴 5 Exam prep | 2 | PYQs, timed practice, error revision |

### 35. Mini test (10 questions, 10 marks)

**Q1.** `void fun(int n){ if(n==0)return; printf("%d",n); fun(n-1); }` — `fun(4)` prints?
A. 1234  B. 4321  C. 43210  D. 01234

**Q2.** `void fun(int n){ if(n==0)return; fun(n-1); printf("%d",n); }` — `fun(3)` prints?
A. 321  B. 123  C. 321123  D. 123321

**Q3.** `void fun(int n){ if(n==0)return; printf("%d",n); fun(n-1); printf("%d",n); }` — `fun(2)` prints?
A. 21  B. 12  C. 2112  D. 2121

**Q4.** `int fun(int n){ if(n==0)return 0; return n+fun(n-1); }` — `fun(4)`?
A. 4  B. 6  C. 10  D. 24

**Q5.** `fun(n)` calls `fun(n-1)` twice, base `n==0`, initial n=3. Total calls including base calls?
A. 7  B. 8  C. 15  D. 16

**Q6.** `fib(n)`: if n≤1 return n, else `fib(n-1)+fib(n-2)`. `fib(4)`?
A. 2  B. 3  C. 4  D. 5

**Q7.** T(n)=T(n/2)+1. Time complexity?
A. O(n)  B. O(log n)  C. O(n log n)  D. O(2ⁿ)

**Q8.** `fun(n)` calls `fun(n-1)` twice, base `n==0`. Maximum depth?
A. O(1)  B. O(log n)  C. O(n)  D. O(2ⁿ)

**Q9.** `int x=0;` vs `static int x=0;` — which is shared across calls?
A. Both  B. Only normal local  C. Only static local  D. Neither

**Q10.** `void f(int n){if(n==0)return; printf("%d",n%10); f(n/10);}` — `f(123)` produces?
A. 123  B. 321  C. 0123  D. 231

<details>
<summary><b>🔓 Answer key (pehle khud solve karo)</b></summary>

| Q | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Ans | B | B | C | C | C | B | B | C | C | B |

</details>

### 36. One-page cheat sheet

| Print placement | Behavior |
|---|---|
| Print → Call | ⬇️ Downward |
| Call → Print | ⬆️ Upward |
| Print → Call → Print | ↕️ Both |

- 🟢 Local and parameters: separate copy. 🔴 Static and global: shared.
- Stack depth = maximum active calls, **not** total calls.
- T(n−1)+1 = O(n) · T(n/2)+1 = O(log n) · 2T(n−1)+1 = O(2ⁿ) · 2T(n/2)+1 = O(n) · 2T(n/2)+n = O(n log n)
- Two calls on n−1: C(n) = 2ⁿ⁺¹−1 · Hanoi moves: 2ⁿ−1 · Fib calls: 2F(n+1)−1
- `n--` passes old n · `--n` passes decremented n · `n-1` leaves caller unchanged
- `+` ka left-to-right evaluation assume mat karo · tail-call optimization assume mat karo

### 37. Mastery checklist

- [ ] Base case and recursive case
- [ ] Activation records and call stack
- [ ] Print-before and print-after tracing
- [ ] Recursive return values
- [ ] Local, static and global variables
- [ ] Mutual and nested recursion
- [ ] `n--`, `--n`, `n-1`
- [ ] Array and pointer recursion
- [ ] Linked-list and tree recursion
- [ ] Infinite recursion and termination
- [ ] Recursion tree and call counting
- [ ] Maximum stack depth
- [ ] Time-complexity recurrences
- [ ] Master theorem
- [ ] All available GATE recursion PYQs

---

## 💡 Most important advice

Bhai, 100 questions blindly solve karne ki zaroorat nahi. Har question ke baad pooch:

1. Function kitni baar call hua?
2. Stack ki maximum depth kya thi?
3. Output kis order mein aaya?
4. Return value kya tha?
5. Function terminate hua ya nahi?
6. Time aur auxiliary space complexity kya hai?

> [!TIP]
> **Next step:** Teen basic print patterns se start karo, phir 2017–2026 PYQs chronological order mein. Basic stack tracing automatic hone se pehle nested aur static questions par mat jao.

<sub>Sources referenced in the original notes: gate2027.iitm.ac.in · gateiit.in · solvepyq.com</sub>
