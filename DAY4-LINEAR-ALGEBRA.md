>>>>>>>>>>>>>>>>>>>>
>>>>>>>>>>>>>>>>>>
>>>
>>>
>>>
>>>
>>>
>>>
>>
>>
>>
>>
<div align="center">

# 🧮 LINEAR ALGEBRA — FULL MASTERY NOTES
### GATE CSE 2027 · Engineering Mathematics

![GATE](https://img.shields.io/badge/GATE-CSE%202027-00e5ff?style=for-the-badge)
![Subject](https://img.shields.io/badge/Subject-Linear%20Algebra-7c4dff?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Full%20Mastery-ff1744?style=for-the-badge)
![Type](https://img.shields.io/badge/Questions-MCQ%20%7C%20MSQ%20%7C%20NAT-00c853?style=for-the-badge)

```text
┌──[ root@gate2027 ]─[~/engg-maths/linear-algebra]
└─$ cat syllabus.txt
  Matrices · Determinants · Systems of Linear Equations
  Eigenvalues & Eigenvectors · LU Decomposition
```

</div>

---

## 📑 TABLE OF CONTENTS

| # | Module | Marks Value |
|---|--------|-------------|
| 0 | [🗺️ Syllabus Map & Strategy](#0-️-syllabus-map--strategy) | — |
| 1 | [🟦 Matrix Fundamentals](#1--matrix-fundamentals) | ⭐⭐ |
| 2 | [🟥 Determinants](#2--determinants) | ⭐⭐⭐⭐ |
| 3 | [🟩 Inverse & Adjoint](#3--inverse--adjoint) | ⭐⭐⭐ |
| 4 | [🟨 Rank](#4--rank) | ⭐⭐⭐⭐ |
| 5 | [🟪 Systems of Linear Equations](#5--systems-of-linear-equations) | ⭐⭐⭐⭐⭐ |
| 6 | [🟧 Vector Spaces](#6--vector-spaces) | ⭐⭐⭐ |
| 7 | [⚡ Eigenvalues & Eigenvectors](#7--eigenvalues--eigenvectors) | ⭐⭐⭐⭐⭐ |
| 8 | [🔷 Diagonalization & Cayley–Hamilton](#8--diagonalization--cayleyhamilton) | ⭐⭐⭐⭐ |
| 9 | [🔶 LU Decomposition](#9--lu-decomposition) | ⭐⭐⭐⭐ |
| 10 | [🧪 Quadratic Forms & Definiteness (Bonus)](#10--quadratic-forms--definiteness-bonus) | ⭐⭐ |
| 11 | [📐 Orthogonality & Gram–Schmidt (Bonus)](#11--orthogonality--gramschmidt-bonus) | ⭐ |
| 12 | [🎯 Solved PYQ-Style Problems](#12--solved-pyq-style-problems) | ⭐⭐⭐⭐⭐ |
| 13 | [☠️ Trap Vault](#13-️-trap-vault) | ⭐⭐⭐⭐⭐ |
| 14 | [📋 One-Page Formula Sheet](#14--one-page-formula-sheet) | ⭐⭐⭐⭐⭐ |
| 15 | [🔁 Revision Plan & Checklist](#15--revision-plan--checklist) | — |

---

## 0. 🗺️ Syllabus Map & Strategy

> [!NOTE]
> Linear Algebra is a **high-return, low-effort** topic. Typically **2–4 marks** per paper, mostly **NAT/MSQ** on eigenvalues, rank, determinants and systems of equations. Almost every question is solved by **properties**, not by brute-force computation.

```mermaid
flowchart LR
    M["Matrices"] --> D["Determinants"]
    D --> I["Inverse / Adjoint"]
    M --> R["Rank"]
    R --> S["Systems Ax = b"]
    R --> V["Vector Spaces"]
    D --> E["Eigenvalues"]
    E --> DG["Diagonalization"]
    DG --> CH["Cayley-Hamilton"]
    M --> LU["LU Decomposition"]
    S --> LU
    style M fill:#1565c0,color:#fff
    style D fill:#c62828,color:#fff
    style I fill:#2e7d32,color:#fff
    style R fill:#f9a825,color:#000
    style S fill:#6a1b9a,color:#fff
    style V fill:#ef6c00,color:#fff
    style E fill:#00838f,color:#fff
    style DG fill:#283593,color:#fff
    style CH fill:#ad1457,color:#fff
    style LU fill:#4e342e,color:#fff
```

### 🎯 What GATE actually tests

| Pattern | Frequency | Technique |
|---------|-----------|-----------|
| Eigenvalues of a given / special matrix | 🔥🔥🔥 | Trace, determinant, properties, shortcuts |
| Rank / nullity / solution count | 🔥🔥🔥 | Echelon form, rank-nullity |
| Determinant of structured matrix | 🔥🔥 | Row operations, properties |
| Parameter in a system (λ, μ) | 🔥🔥 | Determinant = 0 condition, rank comparison |
| True/False statements (MSQ) | 🔥🔥 | Know the properties cold |
| LU decomposition / complexity | 🔥 | Doolittle, count of operations |
| Diagonalizable? | 🔥 | AM vs GM |

---

## 1. 🟦 Matrix Fundamentals

### 1.1 Notation

An $m \times n$ matrix $A = [a_{ij}]$ has $m$ rows and $n$ columns. A **square** matrix has $m = n$ (order $n$).

### 1.2 Types of Matrices

| Type | Condition | Key Facts |
|------|-----------|-----------|
| **Diagonal** | $a_{ij}=0$ for $i\ne j$ | $\det$ = product of diagonal; powers are element-wise |
| **Scalar** | Diagonal with equal entries $kI$ | Commutes with everything |
| **Identity** $I$ | Scalar with $k=1$ | $AI = IA = A$ |
| **Upper triangular** | $a_{ij}=0$ for $i>j$ | Eigenvalues = diagonal; $\det$ = product of diagonal |
| **Lower triangular** | $a_{ij}=0$ for $i<j$ | Same as above |
| **Symmetric** | $A^T = A$ | Real eigenvalues; orthogonally diagonalizable |
| **Skew-symmetric** | $A^T = -A$ | Diagonal = 0; eigenvalues purely imaginary or 0; odd order ⇒ $\det=0$ |
| **Orthogonal** | $A^TA = I$ | $A^{-1}=A^T$; $\det=\pm1$; $\lvert\lambda\rvert=1$ |
| **Idempotent** | $A^2 = A$ | Eigenvalues $\in\{0,1\}$; $\operatorname{tr}(A)=\operatorname{rank}(A)$ |
| **Involutory** | $A^2 = I$ | Eigenvalues $\in\{+1,-1\}$ |
| **Nilpotent** | $A^k = 0$ | All eigenvalues $0$; $I-A$ is invertible |
| **Singular** | $\det A = 0$ | Not invertible; $0$ is an eigenvalue |
| **Hermitian** | $A^* = A$ (conjugate transpose) | Real eigenvalues |
| **Skew-Hermitian** | $A^* = -A$ | Purely imaginary eigenvalues |
| **Unitary** | $A^*A = I$ | $\lvert\lambda\rvert=1$ |
| **Stochastic (row)** | Non-negative entries, each row sums to 1 | $\lambda=1$ always an eigenvalue |

### 1.3 Operations & Laws

| Operation | Rule |
|-----------|------|
| Addition | Same order; commutative & associative |
| Scalar multiple | $(kA)_{ij} = k\,a_{ij}$ |
| Multiplication | $(AB)_{ij}=\sum_k a_{ik}b_{kj}$; needs cols(A) = rows(B) |
| Associative | $(AB)C = A(BC)$ |
| Distributive | $A(B+C)=AB+AC$ |
| **NOT commutative** | $AB \neq BA$ in general |
| Transpose of product | $(AB)^T = B^TA^T$ |
| Transpose of sum | $(A+B)^T = A^T+B^T$ |
| Product cost | $m\times n$ times $n\times p$ takes $mnp$ multiplications |

> [!WARNING]
> $AB = 0 \not\Rightarrow A=0$ or $B=0$. $AB=AC \not\Rightarrow B=C$ unless $A$ is invertible.
> $(A+B)^2 \ne A^2+2AB+B^2$ unless $AB=BA$.

### 1.4 Trace

$$\operatorname{tr}(A)=\sum_i a_{ii} = \sum \lambda_i$$

- $\operatorname{tr}(A+B)=\operatorname{tr}A+\operatorname{tr}B$ · $\operatorname{tr}(kA)=k\operatorname{tr}A$ · $\operatorname{tr}(A^T)=\operatorname{tr}A$
- $\operatorname{tr}(AB)=\operatorname{tr}(BA)$ and cyclic: $\operatorname{tr}(ABC)=\operatorname{tr}(BCA)=\operatorname{tr}(CAB)$
- $\operatorname{tr}(A^k)=\sum \lambda_i^k$

### 1.5 Symmetric / Skew Decomposition

Every square $A = \underbrace{\tfrac{A+A^T}{2}}_{\text{symmetric}} + \underbrace{\tfrac{A-A^T}{2}}_{\text{skew}}$ — **uniquely**.

### 1.6 Counting Special Matrices

| Matrix class ($n\times n$) | Free entries |
|----------------------------|--------------|
| General | $n^2$ |
| Symmetric | $\dfrac{n(n+1)}{2}$ |
| Skew-symmetric | $\dfrac{n(n-1)}{2}$ |
| Upper / lower triangular | $\dfrac{n(n+1)}{2}$ |
| Diagonal | $n$ |
| Trace-zero | $n^2-1$ |

---

## 2. 🟥 Determinants

### 2.1 Definition & Small Cases

$$\det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc$$

$$\det\begin{bmatrix}a&b&c\\d&e&f\\g&h&i\end{bmatrix}=a(ei-fh)-b(di-fg)+c(dh-eg)$$

**Cofactor expansion** along row $i$: $\det A=\sum_j a_{ij}C_{ij}$, where $C_{ij}=(-1)^{i+j}M_{ij}$.

**Alien cofactors:** $\sum_j a_{ij}C_{kj}=0$ for $i\neq k$.

The full expansion has $n!$ terms ⇒ cofactor method is $O(n!)$. Gaussian elimination is $O(n^3)$.

### 2.2 Effect of Row / Column Operations

| Operation | Effect on $\det$ |
|-----------|------------------|
| Swap two rows (or cols) | Multiplies by $-1$ |
| Multiply one row by $k$ | Multiplies by $k$ |
| Add multiple of one row to another | **Unchanged** |
| Two identical / proportional rows | $\det=0$ |
| A zero row or zero column | $\det=0$ |

### 2.3 Master Property List

| # | Property |
|---|----------|
| 1 | $\det(A^T)=\det A$ |
| 2 | $\det(AB)=\det A\cdot\det B$ |
| 3 | $\det(A+B)\neq\det A+\det B$ ❌ |
| 4 | $\det(kA)=k^n\det A$ |
| 5 | $\det(A^{-1})=\dfrac{1}{\det A}$ |
| 6 | $\det(A^m)=(\det A)^m$ |
| 7 | Triangular / diagonal ⇒ $\det$ = product of diagonal entries |
| 8 | $\det A=\prod \lambda_i$ |
| 9 | Orthogonal ⇒ $\det=\pm1$ |
| 10 | Skew-symmetric of **odd** order ⇒ $\det=0$ |
| 11 | Block triangular: $\det\begin{bmatrix}A&B\\0&D\end{bmatrix}=\det A\cdot\det D$ |
| 12 | Idempotent ⇒ $\det\in\{0,1\}$ |
| 13 | Nilpotent ⇒ $\det=0$ |
| 14 | $\det(I+uv^T)=1+v^Tu$ |
| 15 | $\det(AB)=\det(BA)$ for square $A,B$ |

### 2.4 Special Determinants

**Vandermonde**

$$\det\begin{bmatrix}1&x_1&x_1^2\\1&x_2&x_2^2\\1&x_3&x_3^2\end{bmatrix}=(x_2-x_1)(x_3-x_1)(x_3-x_2)=\prod_{i<j}(x_j-x_i)$$

**"Diagonal $a$, off-diagonal $b$" matrix ($n\times n$)**

$$\det=\bigl(a+(n-1)b\bigr)\,(a-b)^{\,n-1}$$

**All-ones matrix $J$** ($n\ge2$): $\det J=0$.

**Circulant 3×3** $\begin{bmatrix}a&b&c\\c&a&b\\b&c&a\end{bmatrix}$: $\det=a^3+b^3+c^3-3abc=(a+b+c)(a^2+b^2+c^2-ab-bc-ca)$

### 2.5 Speed Technique

```text
1. Scan for a zero row/col or proportional rows  → det = 0 instantly
2. Row-reduce to triangular (only "add multiple" ops keeps det unchanged)
3. Multiply the diagonal. Track swaps (×-1) and scalings (÷k).
4. For structured matrices → use the eigenvalue product: det = Π λ
```

---

## 3. 🟩 Inverse & Adjoint

### 3.1 Adjoint

$\operatorname{adj}(A)=C^T$, where $C$ is the matrix of cofactors.

$$A\cdot\operatorname{adj}(A)=\operatorname{adj}(A)\cdot A=\det(A)\,I$$

$$A^{-1}=\frac{\operatorname{adj}(A)}{\det A}\qquad(\det A\neq0)$$

### 3.2 Adjoint Identities ($n\times n$)

| Identity | Formula |
|----------|---------|
| $\det(\operatorname{adj}A)$ | $(\det A)^{\,n-1}$ |
| $\operatorname{adj}(\operatorname{adj}A)$ | $(\det A)^{\,n-2}\,A$ |
| $\det(\operatorname{adj}(\operatorname{adj}A))$ | $(\det A)^{(n-1)^2}$ |
| $\operatorname{adj}(kA)$ | $k^{\,n-1}\operatorname{adj}A$ |
| $\operatorname{adj}(AB)$ | $\operatorname{adj}B\cdot\operatorname{adj}A$ |
| $\operatorname{adj}(A^T)$ | $(\operatorname{adj}A)^T$ |
| $\operatorname{adj}(A^{-1})$ | $(\operatorname{adj}A)^{-1}=\dfrac{A}{\det A}$ |
| $\operatorname{adj}(I)$ | $I$ |
| Eigenvalues of $\operatorname{adj}A$ | $\dfrac{\det A}{\lambda_i}$ |

### 3.3 Inverse Rules

| Rule | Formula |
|------|---------|
| Existence | $\det A\neq0$ ⇔ $\operatorname{rank}=n$ ⇔ no zero eigenvalue |
| Product | $(AB)^{-1}=B^{-1}A^{-1}$ |
| Transpose | $(A^T)^{-1}=(A^{-1})^T$ |
| Scalar | $(kA)^{-1}=\tfrac1kA^{-1}$ |
| Double | $(A^{-1})^{-1}=A$ |
| Orthogonal | $A^{-1}=A^T$ |
| Diagonal | invert each diagonal entry |
| Triangular | inverse is triangular (same type) |
| Symmetric | inverse is symmetric |
| 2×2 | $\dfrac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$ |
| Nilpotent $A^k=0$ | $(I-A)^{-1}=I+A+\dots+A^{k-1}$ |

### 3.4 Computing the Inverse

**Gauss–Jordan:** row-reduce $[\,A\mid I\,]\to[\,I\mid A^{-1}\,]$. Cost $O(n^3)$.

> [!TIP]
> If $A^2-5A+6I=0$ and $A$ is invertible, multiply by $A^{-1}$: $A-5I+6A^{-1}=0\Rightarrow A^{-1}=\tfrac16(5I-A)$.

---

## 4. 🟨 Rank

### 4.1 Definition

$\operatorname{rank}(A)$ = maximum number of linearly independent rows = maximum number of linearly independent columns = order of the largest **non-zero minor** = number of non-zero rows in echelon form = number of pivots.

### 4.2 Properties

| Property | Statement |
|----------|-----------|
| Bound | $\operatorname{rank}(A_{m\times n})\le\min(m,n)$ |
| Transpose | $\operatorname{rank}(A)=\operatorname{rank}(A^T)$ |
| Product | $\operatorname{rank}(AB)\le\min(\operatorname{rank}A,\operatorname{rank}B)$ |
| Sum | $\operatorname{rank}(A+B)\le\operatorname{rank}A+\operatorname{rank}B$ |
| **Sylvester** | $\operatorname{rank}A+\operatorname{rank}B-n\le\operatorname{rank}(AB)$ |
| Gram | $\operatorname{rank}(A^TA)=\operatorname{rank}(A)$ (real $A$) |
| Invariance | Unchanged by elementary ops and by multiplying by invertible matrices |
| Full rank | Square $A$: $\operatorname{rank}=n$ ⇔ invertible |
| Outer product | $\operatorname{rank}(uv^T)=1$ for non-zero $u,v$ |
| Idempotent | $\operatorname{rank}(A)=\operatorname{tr}(A)$ |

### 4.3 Rank of Adjoint

| $\operatorname{rank}(A)$ | $\operatorname{rank}(\operatorname{adj}A)$ |
|--------------------------|--------------------------------------------|
| $n$ | $n$ |
| $n-1$ | $1$ |
| $\le n-2$ | $0$ |

### 4.4 Rank–Nullity Theorem

$$\boxed{\operatorname{rank}(A)+\operatorname{nullity}(A)=n}\qquad(n=\text{number of columns})$$

where $\operatorname{nullity}(A)=\dim\{x:Ax=0\}$.

### 4.5 Finding Rank — Echelon Method

```text
Reduce to row echelon form using row ops only.
rank = number of non-zero rows.

Example:  [1 2 3]      [1 2 3]      [1 2 3]
          [2 4 6]  →   [0 0 0]  →   [0 0 1]  →  rank = 2
          [1 2 4]      [0 0 1]      [0 0 0]
```

### 4.6 Rank of Eigen-Related Matrices

| Matrix | Rank |
|--------|------|
| All-ones $J_n$ | $1$ |
| $aI+bJ$ with $a\ne0$, $a+nb\neq0$ | $n$ |
| $aI+bJ$ with $a=0$, $b\neq0$ | $1$ |
| $aI+bJ$ with $a\neq0$, $a+nb=0$ | $n-1$ |

---

## 5. 🟪 Systems of Linear Equations

### 5.1 Setup

$Ax=b$, with $A$ of order $m\times n$ ($m$ equations, $n$ unknowns). Augmented matrix $[A\mid b]$. Let $r=\operatorname{rank}(A)$.

### 5.2 Rouché–Capelli (Consistency Theorem)

```mermaid
flowchart TD
    S["Ax = b"] --> Q{"rank A = rank of augmented?"}
    Q -- "No" --> N["NO SOLUTION - inconsistent"]
    Q -- "Yes" --> Q2{"rank A = n ?"}
    Q2 -- "Yes" --> U["UNIQUE solution"]
    Q2 -- "No" --> I["INFINITELY MANY - n minus r free variables"]
    style S fill:#6a1b9a,color:#fff
    style N fill:#c62828,color:#fff
    style U fill:#2e7d32,color:#fff
    style I fill:#f9a825,color:#000
```

| Condition | Result |
|-----------|--------|
| $\operatorname{rank}A<\operatorname{rank}[A\mid b]$ | ❌ Inconsistent (no solution) |
| $\operatorname{rank}A=\operatorname{rank}[A\mid b]=n$ | ✅ Unique solution |
| $\operatorname{rank}A=\operatorname{rank}[A\mid b]=r<n$ | ♾️ Infinite solutions with $n-r$ free parameters |

### 5.3 Homogeneous Systems $Ax=0$

- **Always consistent** (trivial solution $x=0$).
- Non-trivial solution exists ⇔ $\operatorname{rank}A<n$.
- Square $A$: non-trivial solution ⇔ $\det A=0$.
- If $m<n$ (fewer equations than unknowns) ⇒ **always** a non-trivial solution.
- Solution set is a subspace of dimension $n-r$.

### 5.4 Structure of the General Solution

$$x=x_p+x_h$$

$x_p$ = any particular solution; $x_h$ ∈ null space of $A$. The solution set of $Ax=b$ ($b\ne0$) is **not** a subspace (it does not contain $0$).

### 5.5 Counting Solutions over a Finite Field

Over $\mathbb{Z}_p$ (prime $p$), a consistent system with rank $r$ and $n$ unknowns has exactly

$$p^{\,n-r}\ \text{solutions.}$$

Example: $\mathbb{Z}_2$, 4 unknowns, rank 3 ⇒ $2^{1}=2$ solutions.

### 5.6 Methods & Complexity

| Method | Requirement | Cost |
|--------|-------------|------|
| **Gaussian elimination** | any | $O(n^3)$ (≈ $\tfrac23n^3$ flops) |
| Back substitution | triangular system | $O(n^2)$ |
| **Gauss–Jordan** | any | $O(n^3)$ (about 1.5× Gaussian) |
| **Cramer's rule** | square, $\det A\neq0$ | $O(n^4)$ using elimination for each of the $n+1$ determinants |
| Inverse method $x=A^{-1}b$ | square, invertible | $O(n^3)$ |
| LU (factor once) | invertible (see §9) | $O(n^3)$ once, then $O(n^2)$ per new $b$ |

**Cramer's rule:** $x_i=\dfrac{\det A_i}{\det A}$, where $A_i$ is $A$ with column $i$ replaced by $b$.

### 5.7 Parameter Problems (🔥 GATE favourite)

For a square system, **unique ⇔ $\det A\ne0$**. Find the parameter value where $\det A=0$, then compare ranks there.

**Template**

```text
x +  y +  z = 6
x + 2y + 3z = 10
x + 2y + λz = μ
```

Subtract equation 2 from equation 3: $(\lambda-3)z=\mu-10$.

| Case | Result |
|------|--------|
| $\lambda\neq3$ | Unique solution (any $\mu$) |
| $\lambda=3,\ \mu\neq10$ | No solution |
| $\lambda=3,\ \mu=10$ | Infinitely many solutions |

### 5.8 Geometric Picture

| Variables | Each equation | Unique solution means |
|-----------|---------------|-----------------------|
| 2 | line in the plane | lines meet at one point |
| 3 | plane in 3D | three planes meet at one point |

- **Column picture:** $Ax=b$ is solvable ⇔ $b\in\operatorname{Col}(A)$.
- **Row picture:** each equation is a hyperplane.

---

## 6. 🟧 Vector Spaces

### 6.1 Definitions

| Term | Meaning |
|------|---------|
| **Subspace** | Non-empty subset closed under addition and scalar multiplication (must contain $0$) |
| **Span** | All linear combinations of given vectors |
| **Linearly independent** | $c_1v_1+\dots+c_kv_k=0\Rightarrow$ all $c_i=0$ |
| **Basis** | Linearly independent **and** spanning |
| **Dimension** | Number of vectors in any basis |

### 6.2 Key Facts

- Any $n+1$ vectors in an $n$-dimensional space are dependent.
- $n$ vectors in $\mathbb{R}^n$ are independent ⇔ $\det[v_1\dots v_n]\neq0$.
- Any set containing the zero vector is dependent.
- Intersection of subspaces is a subspace; **union generally is not**.
- $\dim(U+W)=\dim U+\dim W-\dim(U\cap W)$.

### 6.3 The Four Fundamental Subspaces ($A$ is $m\times n$, rank $r$)

| Subspace | Lives in | Dimension |
|----------|----------|-----------|
| Column space $\operatorname{Col}(A)$ | $\mathbb{R}^m$ | $r$ |
| Row space $\operatorname{Row}(A)$ | $\mathbb{R}^n$ | $r$ |
| Null space $N(A)$ | $\mathbb{R}^n$ | $n-r$ |
| Left null space $N(A^T)$ | $\mathbb{R}^m$ | $m-r$ |

Orthogonality: $\operatorname{Row}(A)\perp N(A)$ and $\operatorname{Col}(A)\perp N(A^T)$.

### 6.4 Dimension Cheat Table

| Space | Dimension |
|-------|-----------|
| $\mathbb{R}^n$ | $n$ |
| All $m\times n$ matrices | $mn$ |
| Symmetric $n\times n$ | $\tfrac{n(n+1)}2$ |
| Skew-symmetric $n\times n$ | $\tfrac{n(n-1)}2$ |
| Trace-zero $n\times n$ | $n^2-1$ |
| Polynomials of degree $\le n$ | $n+1$ |
| $\{x\in\mathbb{R}^n:\ a\cdot x=0\}$ (one equation) | $n-1$ |

### 6.5 Subspace or Not? Quick Verdicts

| Set | Subspace? |
|-----|-----------|
| $\{(x,y,z):x+y+z=0\}$ | ✅ |
| $\{(x,y,z):x+y+z=1\}$ | ❌ (no zero vector) |
| Symmetric matrices | ✅ |
| Invertible matrices | ❌ |
| Singular matrices | ❌ (sum of singular can be invertible) |
| Polynomials of degree **exactly** $n$ | ❌ |
| Upper triangular matrices | ✅ |
| $\{x:Ax=0\}$ | ✅ |
| $\{x:Ax=b\},\ b\ne0$ | ❌ |
| $\{(x,y):xy=0\}$ | ❌ (union of two axes) |

---

## 7. ⚡ Eigenvalues & Eigenvectors

### 7.1 Definition

$$Av=\lambda v,\quad v\neq0\qquad\Longleftrightarrow\qquad\det(A-\lambda I)=0$$

The **characteristic polynomial** for a $3\times3$ matrix:

$$\lambda^3-S_1\lambda^2+S_2\lambda-S_3=0$$

| Symbol | Meaning |
|--------|---------|
| $S_1$ | $\operatorname{tr}(A)=\sum\lambda_i$ |
| $S_2$ | Sum of principal $2\times2$ minors $=\sum_{i<j}\lambda_i\lambda_j$ |
| $S_3$ | $\det A=\lambda_1\lambda_2\lambda_3$ |

### 7.2 The 2×2 Shortcut ⚡

$$\lambda^2-\operatorname{tr}(A)\,\lambda+\det(A)=0\ \Rightarrow\ \lambda=\frac{t\pm\sqrt{t^2-4d}}{2}$$

### 7.3 Finding Eigenvectors

```text
1. Find eigenvalues λ from det(A − λI) = 0
2. For each λ, solve (A − λI)v = 0
3. Eigenvectors for λ  =  null space of (A − λI)  (excluding 0)
```

### 7.4 Master Property Table

| If $A$ has eigenvalue $\lambda$ | Then |
|---------------------------------|------|
| $kA$ | $k\lambda$ |
| $A+kI$ | $\lambda+k$ |
| $A^m$ | $\lambda^m$ |
| $A^{-1}$ (if invertible) | $1/\lambda$ |
| $p(A)$ (any polynomial) | $p(\lambda)$ |
| $A^T$ | same $\lambda$ (eigenvectors may differ) |
| $\operatorname{adj}A$ | $\det A/\lambda$ |
| $AB$ and $BA$ | same non-zero eigenvalues |
| Similar matrix $P^{-1}AP$ | same eigenvalues |

**Same eigenvectors** are kept for $A^m$, $A^{-1}$, $A+kI$, $kA$, $p(A)$.

### 7.5 Sum, Product & Trace Laws

$$\sum\lambda_i=\operatorname{tr}(A),\qquad\prod\lambda_i=\det(A),\qquad\sum\lambda_i^k=\operatorname{tr}(A^k)$$

- $A$ is singular ⇔ $0$ is an eigenvalue.
- A triangular matrix has eigenvalues = its diagonal entries.

### 7.6 Eigenvalues by Matrix Type

| Matrix type | Eigenvalues |
|-------------|-------------|
| Real symmetric / Hermitian | **Real** |
| Skew-symmetric / skew-Hermitian | Purely imaginary or $0$ |
| Orthogonal / unitary | $\lvert\lambda\rvert=1$ |
| Idempotent ($A^2=A$) | $0$ or $1$ |
| Involutory ($A^2=I$) | $\pm1$ |
| Nilpotent | all $0$ |
| Positive definite | all $>0$ |
| Positive semi-definite ($A^TA$) | all $\ge0$ |
| Row-stochastic | $1$ is an eigenvalue; $\lvert\lambda\rvert\le1$ |
| Real matrix, complex $\lambda$ | Appear in **conjugate pairs** |

> [!IMPORTANT]
> **Reading eigenvalues off an equation:** if $A$ satisfies a polynomial, e.g. $A^2-3A+2I=0$, every eigenvalue satisfies $\lambda^2-3\lambda+2=0\Rightarrow\lambda\in\{1,2\}$. Likewise $A^3=A\Rightarrow\lambda\in\{0,1,-1\}$.

### 7.7 Special Matrices — Memorise

| Matrix ($n\times n$) | Eigenvalues |
|----------------------|-------------|
| All-ones $J$ | $n$ (once), $0$ ($n-1$ times) |
| Diagonal $d$, off-diagonal $o$ | $d+(n-1)o$ (once), $d-o$ ($n-1$ times) |
| $aI+bJ$ | $a+nb$ (once), $a$ ($n-1$ times) |
| Rank-1: $uv^T$ | $v^Tu$ (once), $0$ ($n-1$ times) |
| Any matrix whose **every row sums to $s$** | $s$ is an eigenvalue (eigenvector $\mathbf 1$) |
| Rotation by $\theta$ in 2D | $e^{\pm i\theta}$ (real only if $\theta=0,\pi$) |
| Cyclic permutation matrix | the $n$-th roots of unity |
| $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ | $+1,\ -1$ |
| Companion matrix of $p(x)$ | roots of $p$ |

### 7.8 Multiplicities

| Term | Meaning |
|------|---------|
| **Algebraic multiplicity (AM)** | Times $\lambda$ appears as a root of the characteristic polynomial |
| **Geometric multiplicity (GM)** | $\dim N(A-\lambda I)=n-\operatorname{rank}(A-\lambda I)$ |

$$1\le\text{GM}(\lambda)\le\text{AM}(\lambda)$$

- Eigenvectors for **distinct** eigenvalues are linearly independent.
- Eigenvectors of a **real symmetric** matrix for distinct eigenvalues are **orthogonal**.
- Multiplicity of eigenvalue $0$: $\text{GM}=\text{nullity}(A)$.
- The number of non-zero eigenvalues (with AM) is $\le\operatorname{rank}(A)$.

### 7.9 Eigen-Computation Flow

```mermaid
flowchart LR
    A["Given A"] --> B["Form det of A minus lambda I"]
    B --> C["Solve for lambda"]
    C --> D["For each lambda solve A minus lambda I times v = 0"]
    D --> E["Eigenvectors = null space basis"]
    style A fill:#00838f,color:#fff
    style B fill:#1565c0,color:#fff
    style C fill:#6a1b9a,color:#fff
    style D fill:#ef6c00,color:#fff
    style E fill:#2e7d32,color:#fff
```

### 7.10 Worked Examples

**Example 1 — symmetric 2×2**

$A=\begin{bmatrix}2&1\\1&2\end{bmatrix}$: $t=4,\ d=3\Rightarrow\lambda^2-4\lambda+3=0\Rightarrow\lambda=1,3$.
For $\lambda=3$: $(A-3I)v=0\Rightarrow v=(1,1)^T$. For $\lambda=1$: $v=(1,-1)^T$. (Orthogonal, as expected.)

**Example 2 — triangular**

$A=\begin{bmatrix}1&2&3\\0&4&5\\0&0&6\end{bmatrix}$ ⇒ eigenvalues $1,4,6$ directly.

**Example 3 — defective matrix**

$A=\begin{bmatrix}2&1\\0&2\end{bmatrix}$: $\lambda=2$ with AM $=2$. $A-2I=\begin{bmatrix}0&1\\0&0\end{bmatrix}$ has rank 1 ⇒ GM $=2-1=1$. Only one eigenvector direction ⇒ **not diagonalizable**.

**Example 4 — functions of eigenvalues**

$A$ has eigenvalues $1,2,3$. Then eigenvalues of $A^2+I$ are $2,5,10$ ⇒ $\det(A^2+I)=100$ and $\operatorname{tr}(A^2)=1+4+9=14$.

---

## 8. 🔷 Diagonalization & Cayley–Hamilton

### 8.1 Diagonalization

$A$ is **diagonalizable** if there exists invertible $P$ with

$$A=PDP^{-1},\qquad D=\operatorname{diag}(\lambda_1,\dots,\lambda_n),\ \ P=[v_1\ \cdots\ v_n]$$

$$A^k=PD^kP^{-1}$$

### 8.2 When is $A$ Diagonalizable?

```mermaid
flowchart TD
    A["n x n matrix A"] --> B{"n distinct eigenvalues?"}
    B -- "Yes" --> Y["DIAGONALIZABLE"]
    B -- "No" --> C{"Real symmetric or normal?"}
    C -- "Yes" --> Y
    C -- "No" --> D{"GM = AM for every eigenvalue?"}
    D -- "Yes" --> Y
    D -- "No" --> N["NOT diagonalizable"]
    style Y fill:#2e7d32,color:#fff
    style N fill:#c62828,color:#fff
```

| Statement | Truth |
|-----------|-------|
| $n$ distinct eigenvalues ⇒ diagonalizable | ✅ (sufficient, **not necessary**) |
| Diagonalizable ⇔ $n$ linearly independent eigenvectors | ✅ |
| Diagonalizable ⇔ GM = AM for every eigenvalue | ✅ |
| Real symmetric ⇒ orthogonally diagonalizable ($A=QDQ^T$) | ✅ Spectral theorem |
| Repeated eigenvalue ⇒ not diagonalizable | ❌ (e.g. $I$ is diagonalizable) |
| Invertible ⇒ diagonalizable | ❌ |
| Diagonalizable ⇒ invertible | ❌ (e.g. $\operatorname{diag}(1,0)$) |
| Nilpotent non-zero ⇒ not diagonalizable | ✅ |

### 8.3 Cayley–Hamilton Theorem

> Every square matrix satisfies its own characteristic equation: $p(A)=0$.

**Uses**

| Use | How |
|-----|-----|
| Compute $A^{-1}$ | Rearrange $p(A)=0$ and multiply by $A^{-1}$ |
| Reduce high powers $A^k$ | Use $p(A)=0$ to express $A^n$ via lower powers |
| Evaluate polynomial in $A$ | Reduce modulo $p$ |

**2×2 inverse formula:** $A^2-tA+dI=0\Rightarrow A^{-1}=\dfrac{tI-A}{d}$.

**Example:** $A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$, $t=5,\ d=-2$.
$A^2-5A-2I=0\Rightarrow A^{-1}=\dfrac{A-5I}{2}=\begin{bmatrix}-2&1\\\tfrac32&-\tfrac12\end{bmatrix}$.

### 8.4 Minimal Polynomial

The monic polynomial $m(x)$ of least degree with $m(A)=0$.

- $m(x)$ divides the characteristic polynomial.
- Every eigenvalue is a root of $m(x)$.
- $A$ is diagonalizable ⇔ $m(x)$ has **only distinct linear factors**.

### 8.5 Similar Matrices

$B=P^{-1}AP$ ⇒ same eigenvalues, trace, determinant, rank, characteristic polynomial. (Eigenvectors differ: $v_B=P^{-1}v_A$.)

### 8.6 Powers: Quick Wins

| Matrix | $A^n$ |
|--------|-------|
| $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ | $\begin{bmatrix}1&n\\0&1\end{bmatrix}$ |
| $\begin{bmatrix}\lambda&0\\0&\mu\end{bmatrix}$ | $\begin{bmatrix}\lambda^n&0\\0&\mu^n\end{bmatrix}$ |
| Idempotent | $A^n=A$ |
| Involutory | $A^n=A$ ($n$ odd), $I$ ($n$ even) |
| Rank-1: $uv^T$ | $(v^Tu)^{\,n-1}\,uv^T$ |

---

## 9. 🔶 LU Decomposition

### 9.1 Idea

Factor $A=LU$ with $L$ **lower** triangular and $U$ **upper** triangular. Then $Ax=b$ is solved in two cheap triangular steps:

```text
Ax = b   ⇒   L(Ux) = b
   1. Solve  L y = b   (forward substitution,  O(n²))
   2. Solve  U x = y   (back substitution,     O(n²))
```

### 9.2 Variants

| Variant | Convention | Applies to |
|---------|------------|------------|
| **Doolittle** | $L$ has **unit diagonal** ($l_{ii}=1$) | general |
| **Crout** | $U$ has **unit diagonal** ($u_{ii}=1$) | general |
| **Cholesky** | $A=LL^T$ | symmetric **positive definite** only |
| **LU with pivoting** | $PA=LU$ ($P$ permutation) | any invertible $A$ |
| **LDU** | $A=LDU$, both unit triangular | general |

### 9.3 Existence & Uniqueness

| Fact | Statement |
|------|-----------|
| Exists (no row swaps) | All **leading principal minors** are non-zero |
| Unique | If $A$ invertible and diagonal of $L$ (or $U$) fixed to 1 |
| May fail | $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ has no LU (zero pivot) — use $PA=LU$ |
| Cholesky | Exists ⇔ $A$ symmetric positive definite |

### 9.4 Doolittle Formulas

For $j\ge i$ (row $i$ of $U$):

$$u_{ij}=a_{ij}-\sum_{k=1}^{i-1}l_{ik}u_{kj}$$

For $i>j$ (column $j$ of $L$):

$$l_{ij}=\frac{1}{u_{jj}}\Bigl(a_{ij}-\sum_{k=1}^{j-1}l_{ik}u_{kj}\Bigr)$$

### 9.5 Worked Example

$$A=\begin{bmatrix}2&1&1\\4&3&3\\8&7&9\end{bmatrix}=\underbrace{\begin{bmatrix}1&0&0\\2&1&0\\4&3&1\end{bmatrix}}_{L}\underbrace{\begin{bmatrix}2&1&1\\0&1&1\\0&0&2\end{bmatrix}}_{U}$$

(Multipliers: $R_2\leftarrow R_2-2R_1$, $R_3\leftarrow R_3-4R_1$, then $R_3\leftarrow R_3-3R_2$.)

**Determinant for free:** $\det A=\det L\cdot\det U=1\cdot(2\cdot1\cdot2)=4$.

**Solve $Ax=b$ with $b=(4,10,24)^T$:**

- Forward: $y_1=4$; $2(4)+y_2=10\Rightarrow y_2=2$; $4(4)+3(2)+y_3=24\Rightarrow y_3=2$
- Back: $2x_3=2\Rightarrow x_3=1$; $x_2+x_3=2\Rightarrow x_2=1$; $2x_1+x_2+x_3=4\Rightarrow x_1=1$
- Solution: $x=(1,1,1)^T$ ✅

### 9.6 Cholesky Example

$A=\begin{bmatrix}4&2\\2&5\end{bmatrix}=LL^T$ with $L=\begin{bmatrix}2&0\\1&2\end{bmatrix}$. Check: $LL^T=\begin{bmatrix}4&2\\2&1+4\end{bmatrix}$ ✅

### 9.7 Complexity

| Task | Cost |
|------|------|
| LU factorization | $\approx\tfrac23n^3$ flops ⇒ $O(n^3)$ |
| Forward / back substitution | $O(n^2)$ each |
| Solve with $k$ right-hand sides | $O(n^3+kn^2)$ — factor **once** |
| Determinant from LU | $O(n^3)$ (product of $U$'s diagonal, with sign of $P$) |
| Cholesky | $\approx\tfrac13n^3$ flops (half of LU) |

> [!TIP]
> **Why LU beats $A^{-1}$:** it is cheaper and numerically more stable, and when $b$ changes you only redo the $O(n^2)$ substitutions.

---

## 10. 🧪 Quadratic Forms & Definiteness (Bonus)

A quadratic form is $Q(x)=x^TAx$ with $A$ symmetric.

| Class | Condition on $x\neq0$ | Eigenvalues | Test |
|-------|----------------------|-------------|------|
| Positive definite | $x^TAx>0$ | all $>0$ | all **leading** principal minors $>0$ (Sylvester) |
| Positive semi-definite | $x^TAx\ge0$ | all $\ge0$ | **all** principal minors $\ge0$ |
| Negative definite | $x^TAx<0$ | all $<0$ | leading minors alternate $-,+,-,\dots$ |
| Indefinite | takes both signs | mixed signs | — |

- $A^TA$ is always positive semi-definite; positive definite if $A$ has full column rank.
- Positive definite ⇒ invertible, Cholesky exists, all diagonal entries $>0$.

> [!WARNING]
> For **semi**-definiteness, checking only leading minors is **not enough** — check all principal minors.

---

## 11. 📐 Orthogonality & Gram–Schmidt (Bonus)

| Concept | Formula |
|---------|---------|
| Dot product | $u\cdot v=\sum u_iv_i$ |
| Norm | $\lVert u\rVert=\sqrt{u\cdot u}$ |
| Orthogonal | $u\cdot v=0$ |
| Projection of $u$ on $v$ | $\dfrac{u\cdot v}{v\cdot v}\,v$ |
| Cauchy–Schwarz | $\lvert u\cdot v\rvert\le\lVert u\rVert\lVert v\rVert$ |
| Orthonormal columns | $Q^TQ=I$ |

**Gram–Schmidt**

$$e_1=v_1,\qquad e_k=v_k-\sum_{j<k}\frac{v_k\cdot e_j}{e_j\cdot e_j}\,e_j$$

Normalize each $e_k$ to get an orthonormal basis ⇒ gives $A=QR$.

---

## 12. 🎯 Solved PYQ-Style Problems

> [!NOTE]
> These are exam-pattern problems built on the standard GATE templates. Solve first, then check.

### Q1 · Adjoint determinant (NAT)
$A$ is $3\times3$ with $\det A=2$. Find $\det\bigl(\operatorname{adj}(2A)\bigr)$.

<details><summary>Solution</summary>

$\operatorname{adj}(2A)=2^{2}\operatorname{adj}A=4\operatorname{adj}A$.
$\det(\operatorname{adj}A)=2^{2}=4$.
$\det(4\operatorname{adj}A)=4^3\cdot4=\boxed{256}$.
</details>

### Q2 · Eigenvalues from an equation (MCQ)
$A^2=A$ and $A$ is $4\times4$ with $\operatorname{tr}(A)=3$. Find $\operatorname{rank}(A)$ and $\det A$.

<details><summary>Solution</summary>

Idempotent ⇒ $\operatorname{rank}=\operatorname{tr}=3$. Rank $3<4$ ⇒ singular ⇒ $\det A=\boxed{0}$, rank $=\boxed{3}$.
</details>

### Q3 · Eigenvalues of a structured matrix (NAT)
$A$ is the $4\times4$ matrix with $3$ on the diagonal and $1$ elsewhere. Find $\det A$.

<details><summary>Solution</summary>

Eigenvalues: $d+(n-1)o=3+3=6$ (once), $d-o=2$ (three times).
$\det A=6\cdot2^3=\boxed{48}$.
</details>

### Q4 · Parameter in a system (MCQ)
For which $k$ does $x+2y+3z=0,\ 2x+3y+kz=0,\ x+y+z=0$ have a non-trivial solution?

<details><summary>Solution</summary>

Need $\det=0$:
$\begin{vmatrix}1&2&3\\2&3&k\\1&1&1\end{vmatrix}=1(3-k)-2(2-k)+3(2-3)=3-k-4+2k-3=k-4$.
So $k=\boxed{4}$.
</details>

### Q5 · Count of solutions over $\mathbb{Z}_2$ (NAT)
A consistent system over $\mathbb{Z}_2$ has 5 unknowns and coefficient-matrix rank 3. How many solutions?

<details><summary>Solution</summary>

$p^{n-r}=2^{5-3}=\boxed{4}$.
</details>

### Q6 · Eigenvalues of $f(A)$ (NAT)
$A$ has eigenvalues $1,2,3$. Find $\det(A^2-3A+2I)$ and $\operatorname{tr}(A^{-1})$.

<details><summary>Solution</summary>

$f(\lambda)=\lambda^2-3\lambda+2=(\lambda-1)(\lambda-2)$ gives $0,0,2$ ⇒ $\det=\boxed{0}$.
$\operatorname{tr}(A^{-1})=1+\tfrac12+\tfrac13=\boxed{\tfrac{11}{6}}$.
</details>

### Q7 · Rank-1 matrix (NAT)
$A=uv^T$ with $u=(1,2,3)^T,\ v=(4,5,6)^T$. Find the non-zero eigenvalue and $\operatorname{rank}A$.

<details><summary>Solution</summary>

Non-zero eigenvalue $=v^Tu=4+10+18=\boxed{32}$; remaining two eigenvalues are $0$; rank $=\boxed{1}$.
</details>

### Q8 · Diagonalizability (MSQ)
Which are diagonalizable? (a) $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ (b) $\begin{bmatrix}2&0\\0&2\end{bmatrix}$ (c) $\begin{bmatrix}1&2\\2&1\end{bmatrix}$ (d) $\begin{bmatrix}0&1\\0&0\end{bmatrix}$

<details><summary>Solution</summary>

(a) ❌ — $\lambda=1$, AM 2, GM 1.
(b) ✅ — already diagonal.
(c) ✅ — real symmetric (eigenvalues $3,-1$).
(d) ❌ — nilpotent non-zero.
Answer: **(b), (c)**.
</details>

### Q9 · Dimension of null space (NAT)
$A$ is $5\times7$ with rank $4$. Find $\dim N(A)$ and $\dim N(A^T)$.

<details><summary>Solution</summary>

$\dim N(A)=n-r=7-4=\boxed{3}$. $\dim N(A^T)=m-r=5-4=\boxed{1}$.
</details>

### Q10 · LU determinant (NAT)
In the Doolittle decomposition $A=LU$, $U$ has diagonal $(3,2,5)$. Find $\det A$.

<details><summary>Solution</summary>

$\det L=1$ (unit diagonal) ⇒ $\det A=3\cdot2\cdot5=\boxed{30}$.
</details>

### Q11 · Reduction by Cayley–Hamilton (NAT)
$A=\begin{bmatrix}1&1\\0&2\end{bmatrix}$. Express $A^2$ as $\alpha A+\beta I$.

<details><summary>Solution</summary>

$t=3,\ d=2$ ⇒ $A^2-3A+2I=0\Rightarrow A^2=3A-2I$. So $\alpha=3,\ \beta=-2$.
</details>

### Q12 · Cramer vs elimination (MCQ)
Time complexity of solving $n$ equations in $n$ unknowns by Gaussian elimination?

<details><summary>Solution</summary>

$\boxed{O(n^3)}$. (Cramer's rule with elimination per determinant is $O(n^4)$; with cofactor expansion it is $O(n!)$ per determinant.)
</details>

---

## 13. ☠️ Trap Vault

| # | ❌ Trap | ✅ Truth |
|---|---------|----------|
| 1 | $\det(A+B)=\det A+\det B$ | False. Only $\det(AB)=\det A\det B$ holds |
| 2 | $\det(kA)=k\det A$ | It is $k^n\det A$ |
| 3 | $AB=BA$ always | Not in general |
| 4 | $AB=0\Rightarrow A=0$ or $B=0$ | False |
| 5 | Row swap leaves $\det$ unchanged | Sign flips |
| 6 | Scaling a row by $k$ leaves $\det$ unchanged | Multiplies by $k$ |
| 7 | Repeated eigenvalue ⇒ not diagonalizable | Check GM vs AM |
| 8 | Distinct eigenvalues needed for diagonalizability | Sufficient, not necessary |
| 9 | $A$ and $A^T$ have same eigenvectors | Same eigenvalues only |
| 10 | $AB$ and $BA$ have different eigenvalues | Same (non-zero) eigenvalues |
| 11 | Solution set of $Ax=b$ is a subspace | Only when $b=0$ |
| 12 | Homogeneous system can be inconsistent | Never — $x=0$ always works |
| 13 | $\operatorname{rank}(AB)=\operatorname{rank}A\cdot\operatorname{rank}B$ | Only $\le\min$ |
| 14 | Skew-symmetric always has $\det=0$ | Only for **odd** order |
| 15 | Symmetric ⇒ positive eigenvalues | Real, not necessarily positive |
| 16 | $(AB)^{-1}=A^{-1}B^{-1}$ | $B^{-1}A^{-1}$ |
| 17 | $(AB)^T=A^TB^T$ | $B^TA^T$ |
| 18 | LU always exists for invertible $A$ | Needs non-zero leading minors (else pivot) |
| 19 | Cholesky works for any symmetric matrix | Needs **positive definite** |
| 20 | $\det(\operatorname{adj}A)=\det A$ | It is $(\det A)^{n-1}$ |
| 21 | Eigenvector can be $0$ | Never; $\lambda$ can be $0$, $v$ cannot |
| 22 | $\operatorname{rank}(A)=$ number of non-zero rows of *any* form | Only of **echelon** form |
| 23 | Cramer's rule works for singular systems | Needs $\det A\neq0$ |
| 24 | Union of two subspaces is a subspace | Generally no |
| 25 | PSD test = leading minors $\ge0$ | Need **all** principal minors |

---

## 14. 📋 One-Page Formula Sheet

```text
╔══════════════════════════════════════════════════════════════════╗
║  DETERMINANT                                                     ║
║  det(AB)=det A·det B   det(kA)=kⁿ det A   det(Aᵀ)=det A         ║
║  det(adj A)=(det A)ⁿ⁻¹   adj(adj A)=(det A)ⁿ⁻² A                ║
║  det = Π λᵢ        triangular → product of diagonal              ║
║  odd-order skew-symmetric → 0                                    ║
╠══════════════════════════════════════════════════════════════════╣
║  INVERSE / RANK                                                  ║
║  A⁻¹ = adj A / det A      (AB)⁻¹ = B⁻¹A⁻¹                        ║
║  rank + nullity = n       rank(AB) ≤ min(rank A, rank B)         ║
║  Sylvester: rank A + rank B − n ≤ rank(AB)                       ║
║  rank(adj A) = n, 1, 0  for rank A = n, n−1, ≤ n−2               ║
╠══════════════════════════════════════════════════════════════════╣
║  Ax = b                                                          ║
║  rank A < rank[A|b]  → none                                      ║
║  rank A = rank[A|b] = n → unique                                 ║
║  rank A = rank[A|b] < n → ∞ (n − r free vars; over Z_p: p^(n−r)) ║
║  Ax = 0 non-trivial ⇔ rank < n ⇔ det = 0 (square)                ║
║  Gauss O(n³)   Cramer O(n⁴)   cofactor O(n!)                     ║
╠══════════════════════════════════════════════════════════════════╣
║  EIGEN                                                           ║
║  Σλ = tr A     Πλ = det A     Σλᵏ = tr(Aᵏ)                       ║
║  2×2: λ² − tλ + d = 0                                            ║
║  p(A) → p(λ)    A⁻¹ → 1/λ    adj A → det A / λ                   ║
║  J(n×n): n, 0,…,0     d on diag, o off: d+(n−1)o, (d−o)×(n−1)    ║
║  uvᵀ: vᵀu, 0,…,0      idempotent {0,1}   involutory {±1}         ║
║  1 ≤ GM ≤ AM     diagonalizable ⇔ GM = AM ∀λ                    ║
║  Cayley–Hamilton: p(A) = 0                                       ║
╠══════════════════════════════════════════════════════════════════╣
║  LU                                                              ║
║  A = LU    Doolittle: L unit-diag    Crout: U unit-diag          ║
║  exists ⇔ leading principal minors ≠ 0    else PA = LU           ║
║  det A = Π uᵢᵢ (Doolittle)    Cholesky A = LLᵀ (SPD)             ║
║  factor O(n³), solve O(n²) per RHS                               ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## 15. 🔁 Revision Plan & Checklist

### 📅 7-Day Mastery Schedule

| Day | Focus | Output |
|-----|-------|--------|
| 1 | Matrix types, operations, trace, determinant properties | Solve 15 determinant problems |
| 2 | Adjoint, inverse, rank, rank–nullity | Solve 15 rank/inverse problems |
| 3 | Systems $Ax=b$, parameter problems, finite fields | Solve 15 system problems |
| 4 | Vector spaces, four subspaces, dimensions | 20 subspace / dimension checks |
| 5 | Eigenvalues, special matrices, properties | 25 eigenvalue problems |
| 6 | Diagonalization, Cayley–Hamilton, LU, Cholesky | 10 problems each |
| 7 | Full mixed PYQ set + Trap Vault + Formula Sheet | Timed 30-minute test |

### ✅ Mastery Checklist

- [ ] I can list all special matrix types and their eigenvalue behaviour from memory
- [ ] I know all effects of row operations on the determinant
- [ ] I can state and use $\det(\operatorname{adj}A)$, $\operatorname{adj}(\operatorname{adj}A)$, $\det(kA)$ instantly
- [ ] I can determine rank by echelon form in under a minute
- [ ] I can apply Rouché–Capelli and handle $\lambda,\mu$ parameter problems
- [ ] I can count solutions over $\mathbb{Z}_p$
- [ ] I know all four fundamental subspace dimensions
- [ ] I can write eigenvalues of $A^k$, $A^{-1}$, $p(A)$, $\operatorname{adj}A$ without computation
- [ ] I know the eigenvalues of $J$, $aI+bJ$ and $uv^T$
- [ ] I can test diagonalizability using AM vs GM
- [ ] I can use Cayley–Hamilton to find $A^{-1}$ and reduce powers
- [ ] I can perform Doolittle LU and solve $Ax=b$ with it
- [ ] I know the existence conditions and complexity of LU / Cholesky
- [ ] I have gone through the Trap Vault twice

### 🧠 Exam-Day Protocol

```text
1. Read the question type (MCQ / MSQ / NAT) before calculating.
2. Look for a property that kills the work (zero row, triangular, trace/det trick).
3. For eigen problems: check trace and determinant first; try the structured-matrix table.
4. For MSQ: verify each option separately — one false property is enough to reject it.
5. Sanity check: det = Πλ, tr = Σλ, rank + nullity = n.
```

---

<div align="center">

```text
[ MODULE COMPLETE ]  Linear Algebra · GATE CSE 2027 · STATUS: ✔ MASTERED
```

⭐ If this helped, star the repo and keep grinding. **AIR < 100** is a system, not a wish.

</div>
