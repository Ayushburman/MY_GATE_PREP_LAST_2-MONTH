# C Programming – Chapter 6: Loops

> **Zero to Advanced · GATE CSE 2027**

Aaj hum C programming ka ek bahut important chapter master karenge: **Loops**.
Is chapter mein hum computer ko ek hi task repeatedly perform karna sikhayenge.

Imagine karo tumhe 1 se 100 tak numbers print karne hain.

Without loops:

```c
printf("1");
printf("2");
printf("3");
// ... 100 times!
```

Loops use karke:

```c
for(int i = 1; i <= 100; i++) {
    printf("%d ", i);
}
```

Bas 3 important expressions aur kaam complete!

---

## Table of Contents

1. [Introduction to Loops](#part-1--introduction-to-loops)
2. [for Loop](#part-2--for-loop)
3. [while Loop](#part-3--while-loop)
4. [do-while Loop](#part-4--do-while-loop)
5. [Nested Loops](#part-5--nested-loops)
6. [break and continue](#part-6--break-and-continue)
7. [Infinite Loops](#part-7--infinite-loops)
8. [GATE Loop Concepts](#part-8--gate-cse-important-loop-concepts)
9. [Tricky Output Questions](#part-9--gate-cse-tricky-output-questions)
10. [Advanced GATE Concepts](#part-10--advanced-gate-concepts)
11. [Master Test](#part-11--gate-cse-master-test)
12. [Revision Sheet](#part-12--one-page-gate-revision-sheet)

---

## PART 1 – Introduction to Loops

### 1. What is a Loop?

**Definition:** A loop is a programming construct that repeatedly executes a block of code as long as a specified condition is satisfied.

Simple Hinglish: Loop ek aisa mechanism hai jo same code ko baar-baar execute karta hai jab tak condition true hai.

### Types of Loops in C

```text
LOOPS IN C
├── for        (Entry-controlled)
├── while      (Entry-controlled)
└── do-while   (Exit-controlled)
```

| Loop       | Condition checking |
| ---------- | ------------------ |
| `for`      | Before execution   |
| `while`    | Before execution   |
| `do-while` | After execution    |

> **Important**
> - `for` and `while` loops zero times bhi execute ho sakte hain.
> - `do-while` loop minimum one time execute hota hai.

---

## PART 2 – for Loop

### 2. What is a for Loop?

Jab humein pata ho ki kisi task ko kitni baar repeat karna hai, tab `for` loop bahut useful hota hai.

**Syntax:**

```c
for(initialization; condition; update) {
    // Code to execute
}
```

| Component      | Meaning                    |
| -------------- | -------------------------- |
| Initialization | Starting value             |
| Condition      | Loop continue hoga ya nahi |
| Update         | Variable update karna      |

#### Example: Print 1 to 5

```c
#include <stdio.h>

int main() {
    int i;

    for(i = 1; i <= 5; i++) {
        printf("%d ", i);
    }

    return 0;
}
```

Output:

```text
1 2 3 4 5
```

### 3. for Loop ka execution step-by-step

| Iteration | i | Condition `i<=5` | Output |
| --------- | - | ---------------- | ------ |
| 1         | 1 | True             | 1      |
| 2         | 2 | True             | 2      |
| 3         | 3 | True             | 3      |
| 4         | 4 | True             | 4      |
| 5         | 5 | True             | 5      |
| 6         | 6 | False            | Stop   |

Total iterations = 5

Execution order:

1. Initialization: `i = 1`
2. Condition: `i <= 5`
3. Body executes.
4. Update: `i++`
5. Condition dobara check.
6. Condition false hone par loop terminate.

> **Golden rule:** Initialization sirf ek baar execute hota hai, condition har iteration se pehle check hoti hai.

### 4. Customizing a for Loop

Start, end aur step change karke loop ka behaviour badal jaata hai:

```c
for(i = start; i <= end; i += step)
```

Example with `start = 0`, `end = 10`, `step = 2`:

```text
0 2 4 6 8 10      (Total iterations: 6)
```

### 5. Different for Loop Examples

**Example A: Print even numbers**

```c
for(int i = 2; i <= 10; i += 2) {
    printf("%d ", i);
}
```

```text
2 4 6 8 10
```

**Example B: Reverse counting**

```c
for(int i = 5; i >= 1; i--) {
    printf("%d ", i);
}
```

```text
5 4 3 2 1
```

**Example C: Sum of first 5 natural numbers**

```c
int sum = 0;

for(int i = 1; i <= 5; i++) {
    sum = sum + i;
}

printf("%d", sum);
```

$$1+2+3+4+5=15$$

```text
15
```

---

## PART 3 – while Loop

### 6. What is a while Loop?

`while` loop tab use hota hai jab humein kisi condition ke true rehne tak code repeatedly execute karna ho.

**Syntax:**

```c
while(condition) {
    // Code to execute
}
```

Unlike `for` loop, initialization aur update hum separately likhte hain.

#### Example: Print 1 to 5

```c
#include <stdio.h>

int main() {
    int i = 1;

    while(i <= 5) {
        printf("%d ", i);
        i++;
    }

    return 0;
}
```

```text
1 2 3 4 5
```

#### Step-by-step execution

| Step | Condition | Action  |
| ---- | --------- | ------- |
| 1    | `1 <= 5`  | Print 1 |
| 2    | `2 <= 5`  | Print 2 |
| 3    | `3 <= 5`  | Print 3 |
| 4    | `4 <= 5`  | Print 4 |
| 5    | `5 <= 5`  | Print 5 |
| 6    | `6 <= 5`  | Stop    |

#### Important: while loop may execute zero times

```c
int i = 10;

while(i <= 5) {
    printf("Hello");
    i++;
}
```

Output: `No output`

Kyun? Condition initially false hai. Body execute hi nahi hogi.

### 7. for vs while Loop

| for loop                                   | while loop                                    |
| ------------------------------------------ | --------------------------------------------- |
| Initialization, condition, update ek jagah | Usually separate statements                   |
| Known iterations ke liye convenient        | Condition-based repetition ke liye convenient |
| Entry-controlled                           | Entry-controlled                              |
| Semicolon-separated 3 expressions          | Only condition in parentheses                 |

> **GATE tip:** Dono loops equivalent behaviour produce kar sakte hain.

```c
for(int i = 1; i <= 5; i++)
    printf("%d ", i);
```

Equivalent:

```c
int i = 1;

while(i <= 5) {
    printf("%d ", i);
    i++;
}
```

---

## PART 4 – do-while Loop

### 8. What is a do-while Loop?

Ye C ka special loop hai jisme pehle code execute hota hai, phir condition check hoti hai.

**Syntax:**

```c
do {
    // Code to execute
} while(condition);
```

> **GATE Important:** `do-while` ek exit-controlled loop hai. Body minimum one time execute hogi, chahe condition false hi kyon na ho.

#### Example: Print 1 to 5

```c
#include <stdio.h>

int main() {
    int i = 1;

    do {
        printf("%d ", i);
        i++;
    } while(i <= 5);

    return 0;
}
```

```text
1 2 3 4 5
```

#### Most important difference

**Program A: while**

```c
int i = 10;

while(i < 5) {
    printf("Hello");
}
```

Output: Nothing.

**Program B: do-while**

```c
int i = 10;

do {
    printf("Hello");
} while(i < 5);
```

Output:

```text
Hello
```

- While → First condition check.
- Do-while → First body execute, then condition check.

### 9. do-while ka semicolon

```c
do {
    printf("Hello");
} while(0);
```

Yahan `while(0);` ke baad semicolon **compulsory** hai. Ye common syntax mistake hai.

### 10. Comparison of All Three Loops

| Property                  | for               | while   | do-while |
| ------------------------- | ----------------- | ------- | -------- |
| Type                      | Entry             | Entry   | Exit     |
| Condition first?          | Yes               | Yes     | No       |
| Minimum executions        | 0                 | 0       | 1        |
| Semicolon after condition | No                | No      | Yes      |
| Initialization            | Usually in header | Outside | Outside  |

---

## PART 5 – Nested Loops

### 11. What is a Nested Loop?

Jab ek loop ke andar doosra loop hota hai, use nested loop kehte hain.

Real-life example: tumhare college mein 3 classrooms hain, har classroom mein 4 students hain. Tumhe har classroom ke students ko count karna hai.

- Outer loop → Classrooms.
- Inner loop → Students.

**Syntax:**

```c
for(initialization; condition; update) {

    for(initialization; condition; update) {
        // Inner loop body
    }

}
```

### 12. Example: Nested for Loop

```c
#include <stdio.h>

int main() {

    for(int i = 1; i <= 3; i++) {
        for(int j = 1; j <= 2; j++) {
            printf("i = %d, j = %d\n", i, j);
        }
    }

    return 0;
}
```

```text
i = 1, j = 1
i = 1, j = 2
i = 2, j = 1
i = 2, j = 2
i = 3, j = 1
i = 3, j = 2
```

**Execution kaise hota hai?**

```text
Outer loop: i = 1  →  Inner loop: j = 1, j = 2
Outer loop: i = 2  →  Inner loop: j = 1, j = 2
Outer loop: i = 3  →  Inner loop: j = 1, j = 2
```

Total executions = 3 × 2 = 6

> **Golden rule:** Har outer loop iteration ke liye inner loop apni complete execution karta hai.

### 13. Nested Loop – Star Pattern

```c
#include <stdio.h>

int main() {

    for(int i = 1; i <= 4; i++) {
        for(int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

```text
*
* *
* * *
* * * *
```

| Outer `i` | Inner `j` iterations | Stars     |
| --------- | -------------------- | --------- |
| 1         | 1                    | `*`       |
| 2         | 2                    | `* *`     |
| 3         | 3                    | `* * *`   |
| 4         | 4                    | `* * * *` |

### 14. Nested Loop – Multiplication Table

```c
for(int i = 1; i <= 3; i++) {
    for(int j = 1; j <= 5; j++) {
        printf("%d ", i * j);
    }
    printf("\n");
}
```

```text
1 2 3 4 5
2 4 6 8 10
3 6 9 12 15
```

#### GATE Concept: Total Iterations

```c
for(int i = 0; i < 5; i++) {
    for(int j = 0; j < 4; j++) {
        printf("*");
    }
}
```

Outer loop = 5 iterations, inner loop = 4 iterations per outer iteration.

$$Total = 5 \times 4 = 20$$

**Answer: 20 executions**

---

## PART 6 – break and continue

### 15. break Statement

`break` current nearest enclosing loop ko terminate karta hai.

```c
#include <stdio.h>

int main() {

    for(int i = 1; i <= 10; i++) {
        if(i == 5) {
            break;
        }
        printf("%d ", i);
    }

    return 0;
}
```

```text
1 2 3 4
```

Jab `i == 5` hua, break execute ho gaya aur loop terminate ho gaya (6–10 execute nahi hue).

### 16. continue Statement

`continue` current iteration ke remaining statements skip karta hai aur next iteration par move karta hai.

```c
#include <stdio.h>

int main() {

    for(int i = 1; i <= 5; i++) {
        if(i == 3) {
            continue;
        }
        printf("%d ", i);
    }

    return 0;
}
```

```text
1 2 4 5
```

- i = 1 → Print
- i = 2 → Print
- i = 3 → Continue, skip print
- i = 4 → Print
- i = 5 → Print

### 17. break vs continue

| break                     | continue                         |
| ------------------------- | -------------------------------- |
| Loop terminate karta hai  | Current iteration skip karta hai |
| Loop ke bahar control     | Next iteration ki taraf control  |
| Remaining iterations stop | Remaining iterations continue    |

#### Very Important: Nested Loop mein break

```c
for(int i = 1; i <= 3; i++) {
    for(int j = 1; j <= 3; j++) {
        if(j == 2)
            break;
        printf("%d%d ", i, j);
    }
}
```

```text
11 21 31
```

Inner loop terminate hua, outer loop continue karta raha.

#### continue in nested loops

`continue` bhi nearest enclosing loop ko affect karta hai.

---

## PART 7 – Infinite Loops

### 18. What is an Infinite Loop?

Jab loop ki termination condition kabhi false nahi hoti, tab infinite loop ban sakta hai.

```c
while(1) {
    printf("Hello ");
}
```

C mein `1` true hai, isliye loop continuously execute hota rahega.

### 19. Types of Infinite Loops

**A. Infinite while loop**

```c
while(1) {
    printf("Hello");
}
```

**B. Infinite for loop**

```c
for(;;) {
    printf("Hello");
}
```

Yahan teeno expressions omitted hain.

**C. Infinite do-while loop**

```c
do {
    printf("Hello");
} while(1);
```

**D. Accidental Infinite Loop**

```c
int i = 1;

while(i <= 5) {
    printf("%d ", i);
}
```

Problem: `i++` missing hai. `i` ki value hamesha 1 rahegi, condition always true rahegi.

#### How to stop an infinite loop?

- `break` use kar sakte ho.
- Proper termination condition use karo.
- Required update statement likho.

```c
int i = 1;

while(1) {
    printf("%d ", i);
    i++;

    if(i > 5)
        break;
}
```

```text
1 2 3 4 5
```

---

## PART 8 – GATE CSE Important Loop Concepts

### 20. Loop Counting and Time Complexity

GATE mein loops ke questions sirf output tak limited nahi hote. Iterations aur time complexity bhi poochhi ja sakti hai.

**Pattern 1: Linear Loop**

```c
for(int i = 1; i <= n; i++) {
    printf("*");
}
```

Iterations: $n$ → Time complexity: $O(n)$

**Pattern 2: Increment by 2**

```c
for(int i = 0; i < n; i += 2) {
    printf("*");
}
```

Iterations ≈ $\lceil n/2 \rceil$ → Time complexity: $O(n)$

**Pattern 3: Multiplication by 2**

```c
for(int i = 1; i < n; i *= 2) {
    printf("*");
}
```

Values: $1, 2, 4, 8, 16, \ldots$ → Number of iterations ≈ $\log n$ → Time complexity: $O(\log n)$

**Pattern 4: Nested Linear Loops**

```c
for(int i = 0; i < n; i++) {
    for(int j = 0; j < n; j++) {
        printf("*");
    }
}
```

Total iterations: $n \times n = n^2$ → Time complexity: $O(n^2)$

**Pattern 5: Triangular Loop**

```c
for(int i = 1; i <= n; i++) {
    for(int j = 1; j <= i; j++) {
        printf("*");
    }
}
```

$$1+2+3+\cdots+n = \frac{n(n+1)}{2}$$

Time complexity: $O(n^2)$

### GATE Loop Complexity Cheat Sheet

| Loop pattern           | Complexity    |
| ---------------------- | ------------- |
| `i++`                  | $O(n)$        |
| `i += 2`               | $O(n)$        |
| `i *= 2`               | $O(\log n)$   |
| `i /= 2`               | $O(\log n)$   |
| Two nested n loops     | $O(n^2)$      |
| Three nested n loops   | $O(n^3)$      |
| Triangular nested loop | $O(n^2)$      |
| Outer n, inner log n   | $O(n\log n)$  |

---

## PART 9 – GATE CSE Tricky Output Questions

**Exam Practice · Easy → Hard**

Ab actual GATE-style output prediction practice karte hain.

### Q1. Basic for Loop

```c
int i;

for(i = 1; i <= 5; i++) {
    printf("%d ", i);
}
```

Output: `1 2 3 4 5` (Iterations = 5)

### Q2. Reverse Loop

```c
int i;

for(i = 5; i >= 1; i--) {
    printf("%d ", i);
}
```

Output: `5 4 3 2 1`

### Q3. while Loop

```c
int i = 1;

while(i < 5) {
    printf("%d ", i);
    i += 2;
}
```

- i = 1 → Print 1
- i = 3 → Print 3
- i = 5 → Stop

Answer: `1 3`

### Q4. do-while Trap

```c
int i = 10;

do {
    printf("%d ", i);
    i++;
} while(i < 5);
```

Answer: `10` — do-while minimum one time execute hota hai.

### Q5. break

```c
for(int i = 1; i <= 5; i++) {
    if(i == 3)
        break;
    printf("%d ", i);
}
```

Answer: `1 2`

### Q6. continue

```c
for(int i = 1; i <= 5; i++) {
    if(i == 3)
        continue;
    printf("%d ", i);
}
```

Answer: `1 2 4 5`

### Q7. Nested Loop

```c
for(int i = 1; i <= 3; i++) {
    for(int j = 1; j <= 2; j++) {
        printf("*");
    }
}
```

Output: `******` (Total executions = 6)

### Q8. Loop with Multiplication

```c
int i = 1;

while(i <= 16) {
    printf("%d ", i);
    i *= 2;
}
```

Output: `1 2 4 8 16` (Total iterations = 5)

### Q9. Empty Loop Body

```c
int i;

for(i = 0; i < 5; i++);

printf("%d", i);
```

Answer: `5`

> **Important:** `for` ke baad semicolon hai, isliye loop ka body empty hai. `printf()` loop ke bahar execute hota hai.

### Q10. Multiple Variables in for Loop

```c
int i, j;

for(i = 1, j = 5; i <= 3; i++, j--) {
    printf("%d %d\n", i, j);
}
```

```text
1 5
2 4
3 3
```

Remember: Comma-separated expressions initialization aur update mein use ho sakte hain.

### Q11. Nested Loop with break

```c
for(int i = 1; i <= 3; i++) {
    for(int j = 1; j <= 3; j++) {
        if(j == 2)
            break;
        printf("%d%d ", i, j);
    }
}
```

Answer: `11 21 31` — inner loop break hone ke baad outer loop continue karta hai.

### Q12. continue in while

```c
int i = 0;

while(i < 5) {
    i++;

    if(i == 3)
        continue;

    printf("%d ", i);
}
```

Answer: `1 2 4 5`

> **Notice:** `i++` continue se pehle hai, isliye loop terminate properly hota hai.

---

## PART 10 – Advanced GATE Concepts

### 21. for Loop ke Three Expressions Optional Hain

C mein `for` loop ke initialization, condition aur update expressions optional hain.

```c
int i = 1;

for(; i <= 5; ) {
    printf("%d ", i);
    i++;
}
```

```text
1 2 3 4 5
```

Ye valid C hai.

### 22. for(;;) – Infinite Loop

```c
for(;;) {
    printf("Hello");
}
```

Condition omitted hai. C standard ke according omitted controlling expression ko non-zero maana jata hai. Therefore, infinite loop.

### 23. continue in for vs while

Ye GATE ka tricky concept hai.

**In for loop:**

```c
for(int i = 1; i <= 5; i++) {
    if(i == 3)
        continue;
    printf("%d ", i);
}
```

`continue` ke baad update expression `i++` execute hota hai, phir condition check hoti hai.

**In while loop:**

```c
int i = 1;

while(i <= 5) {
    if(i == 3)
        continue;

    printf("%d ", i);
    i++;
}
```

**Infinite loop!** Jab `i = 3` hoga, `continue` execute hoga, `i++` skip ho jayega, aur `i` ki value 3 hi rahegi.

Correct version:

```c
int i = 1;

while(i <= 5) {
    if(i == 3) {
        i++;
        continue;
    }

    printf("%d ", i);
    i++;
}
```

```text
1 2 4 5
```

### 24. Scope of Loop Variable

```c
for(int i = 1; i <= 3; i++) {
    printf("%d ", i);
}

printf("%d", i);
```

**Compilation Error**

`i` ko `for` statement mein declare kiya gaya hai. Iska scope loop statement aur uske body tak hai. Loop ke bahar `i` accessible nahi hai.

---

## PART 11 – GATE CSE Master Test

Ab tumhara actual practice test. Ismein output prediction, iteration counting, complexity aur conceptual traps mix hain.

**Q1. What is the output?**

```c
int i=1;
while(i<=4){
    printf("%d ",i);
    i++;
}
```

- [ ] `1 2 3 4`
- [ ] `0 1 2 3`
- [ ] `1 2 3`
- [ ] Infinite loop

**Q2. What is the output?**

```c
int i=5;
do {
    printf("%d ",i);
    i--;
} while(i>5);
```

- [ ] No output
- [ ] `5`
- [ ] `5 4`
- [ ] Infinite loop

**Q3. How many times does printf execute?**

```c
for(int i=1;i<=5;i++){
    for(int j=1;j<=i;j++){
        printf("*");
    }
}
```

- [ ] 5
- [ ] 10
- [ ] 15
- [ ] 25

**Q4. What is the output?**

```c
for(int i=1;i<=5;i++){
    if(i==3) continue;
    printf("%d ",i);
}
```

- [ ] `1 2 3 4 5`
- [ ] `1 2 4 5`
- [ ] `1 2`
- [ ] `3 4 5`

**Q5. What is the time complexity?**

```c
for(int i=1;i<n;i*=2){
    printf("*");
}
```

- [ ] O(n)
- [ ] O(n²)
- [ ] O(log n)
- [ ] O(1)

**Q6. What is the output?**

```c
int i;
for(i=0;i<4;i++);
printf("%d",i);
```

- [ ] `0`
- [ ] `3`
- [ ] `4`
- [ ] No output

**Q7. Which loop executes at least once?**

- [ ] for
- [ ] while
- [ ] do-while
- [ ] All loops

**Q8. What is the output?**

```c
for(int i=1;i<=3;i++){
    for(int j=1;j<=3;j++){
        if(j==2) break;
        printf("%d%d ",i,j);
    }
}
```

- [ ] `11 12 13`
- [ ] `11 21 31`
- [ ] `11 22 33`
- [ ] `11`

**Q9. What is the time complexity?**

```c
for(int i=0;i<n;i++){
    for(int j=0;j<n;j++){
        printf("*");
    }
}
```

- [ ] O(n)
- [ ] O(log n)
- [ ] O(n²)
- [ ] O(2n)

**Q10. What is the output?**

```c
int i=1;
while(i<=3){
    if(i==2) continue;
    printf("%d",i);
    i++;
}
```

- [ ] `13`
- [ ] `123`
- [ ] `1`
- [ ] Infinite loop

<details>
<summary><b>Answer Key</b></summary>

| Q  | Answer                                   |
| -- | ---------------------------------------- |
| 1  | `1 2 3 4`                                |
| 2  | `5`                                      |
| 3  | 15                                       |
| 4  | `1 2 4 5`                                |
| 5  | O(log n)                                 |
| 6  | `4`                                      |
| 7  | do-while                                 |
| 8  | `11 21 31`                               |
| 9  | O(n²)                                    |
| 10 | Infinite loop (prints `1`, then stuck at `i == 2`) |

</details>

---

## PART 12 – One-Page GATE Revision Sheet

### Loops – Final Cheat Sheet

**Loop types**

- `for` → Entry-controlled.
- `while` → Entry-controlled.
- `do-while` → Exit-controlled.

**Execution rules**

- `for`: Initialization → Condition → Body → Update.
- `while`: Condition → Body → Update (if written in body).
- `do-while`: Body → Condition.

**Control statements**

- `break` → Exit nearest loop.
- `continue` → Skip current iteration.
- Nested loop `break` → Only nearest loop exits.

**GATE traps**

- `for(;;)` → Infinite loop.
- `while(0)` → Zero executions.
- `do { } while(0);` → One execution.
- `for(...);` → Empty loop body.
- `continue` in while can skip update.
- Loop variable declared in `for` may not be accessible outside it.

**Complexity**

- Linear → $O(n)$
- Doubling / Halving → $O(\log n)$
- Two nested linear loops → $O(n^2)$
- Three nested linear loops → $O(n^3)$
- Triangular loop → $O(n^2)$

---

## Next Chapter – Arrays in C Programming

1. Introduction to Arrays
2. Declaration and Initialization
3. 1D Arrays
4. 2D Arrays and Matrices
5. Array Memory Representation
6. Row-major and Column-major Order
7. Array Address Calculation
8. GATE CSE PYQs and Output Prediction

> **GATE 2027 study advice:** Loops ko tab master maana jayega jab tum bina execute kiye code ki iterations, output aur time complexity calculate kar sako. Especially nested loops, `continue`, `break` aur logarithmic loops ki practice zaroor karna.
