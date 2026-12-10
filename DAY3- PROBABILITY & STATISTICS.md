<div align="center">

# 📊 PROBABILITY & STATISTICS — FULL MASTERY NOTES
### GATE CSE 2027 · Engineering Mathematics

![GATE](https://img.shields.io/badge/GATE-CSE%202027-blueviolet?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Full%20Mastery-critical?style=for-the-badge)
![Topics](https://img.shields.io/badge/Coverage-Syllabus%20%2B%20CSE%20Power--Ups-success?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-GitHub%20README-informational?style=for-the-badge)

**Counting → Probability → Bayes → Statistics → Random Variables → Distributions → Limit Theorems → CSE Applications → PYQ-style Practice**

</div>

> [!IMPORTANT]
> **Official GATE CSE syllabus (Probability & Statistics):** Random variables · Uniform, Normal, Exponential, Poisson, Binomial distributions · Mean, Median, Mode, Standard Deviation · Conditional Probability · Bayes' Theorem.
> Counting (permutations & combinations) sits under Discrete Mathematics but is the **engine** of every probability question, so it is included here.

> [!TIP]
> Probability & Statistics usually contributes a few questions per paper (roughly 2–6 marks; verify from PYQ trends). Questions are short, formula-heavy and **high-accuracy** — a topic where full mastery converts directly into marks. No statistical tables are provided; questions normally give any needed Φ value, but memorise the common ones in §7.

---

## 📑 Table of Contents

| # | Section | Core idea |
|---|---------|-----------|
| 0 | [Syllabus map & strategy](#0-syllabus-map--strategy) | What to study, in what order |
| 1 | [Counting toolkit](#1-counting-toolkit) | nPr, nCr, stars & bars, derangements |
| 2 | [Probability foundations](#2-probability-foundations) | Axioms, addition rule, classical models |
| 3 | [Conditional probability, independence, Bayes](#3-conditional-probability-independence-bayes) | The most-tested block |
| 4 | [Descriptive statistics](#4-descriptive-statistics) | Mean, median, mode, variance, SD |
| 5 | [Random variables](#5-random-variables) | PMF, PDF, CDF, E[X], Var(X), MGF |
| 6 | [Discrete distributions](#6-discrete-distributions) | Bernoulli, Binomial, Geometric, Poisson… |
| 7 | [Continuous distributions](#7-continuous-distributions) | Uniform, Exponential, Normal |
| 8 | [Joint distributions, covariance, regression](#8-joint-distributions-covariance-correlation-regression) | Two-variable problems |
| 9 | [Inequalities & limit theorems](#9-inequalities--limit-theorems) | Markov, Chebyshev, LLN, CLT |
| 10 | [CSE power-ups](#10-cse-power-ups) | Hashing, quicksort, ALOHA, reliability |
| 11 | [Worked examples](#11-worked-examples) | 16 solved problems |
| 12 | [Trap vault](#12-trap-vault) | Where marks are lost |
| 13 | [Practice set + answers](#13-practice-set--answers) | 20 PYQ-style questions |
| 14 | [One-page formula sheet](#14-one-page-formula-sheet) | Last-hour revision |

---

## 0. Syllabus map & strategy

```mermaid
flowchart LR
    A["Counting"] --> B["Probability axioms"]
    B --> C["Conditional and Bayes"]
    C --> D["Random variables"]
    D --> E["Discrete distributions"]
    D --> F["Continuous distributions"]
    E --> G["Expectation, variance, MGF"]
    F --> G
    G --> H["Joint, covariance, regression"]
    G --> I["Markov, Chebyshev, CLT"]
    D --> J["Descriptive statistics"]
```

### 🎯 Priority order (by return on time)

| Priority | Topic | Why |
|:--:|-------|-----|
| 🔴 1 | Conditional probability + Bayes + independence | Appears almost every year |
| 🔴 2 | Binomial, Poisson, Normal, Exponential, Uniform | Named in the syllabus |
| 🟠 3 | Expectation & variance (linearity, indicators) | Solves "expected number of …" fast |
| 🟠 4 | Mean/median/mode/SD properties | Quick marks, trap-heavy |
| 🟡 5 | Counting-based probability (dice, cards, balls) | Needed for base cases |
| 🟡 6 | Joint distributions, covariance, regression | Occasional, multi-step |
| 🟢 7 | Markov/Chebyshev/CLT | Rare but cheap |

---

## 1. Counting toolkit

| Situation | Formula | Example |
|-----------|---------|---------|
| Rule of product / sum | $m \times n$ / $m + n$ | — |
| Arrange $r$ of $n$ distinct | $P(n,r)=\dfrac{n!}{(n-r)!}$ | 5 books, choose and order 3: 60 |
| Choose $r$ of $n$ | $\dbinom{n}{r}=\dfrac{n!}{r!\,(n-r)!}$ | 52 choose 5 = 2,598,960 |
| Symmetry | $\dbinom{n}{r}=\dbinom{n}{n-r}$ | — |
| Pascal | $\dbinom{n}{r}=\dbinom{n-1}{r}+\dbinom{n-1}{r-1}$ | — |
| Arrangements with repeats | $\dfrac{n!}{n_1!\,n_2!\cdots n_k!}$ | MISSISSIPPI = $\frac{11!}{4!\,4!\,2!}=34650$ |
| Circular arrangements | $(n-1)!$ (÷2 if reflections are same) | — |
| $n$ distinct objects → $k$ distinct boxes | $k^n$ | — |
| Non-negative solutions of $x_1+\dots+x_k=n$ | $\dbinom{n+k-1}{k-1}$ | Stars & bars |
| Positive solutions (each $x_i\ge1$) | $\dbinom{n-1}{k-1}$ | — |
| Non-adjacent: choose $k$ of $n$ in a line | $\dbinom{n-k+1}{k}$ | Gap method |
| Subsets of an $n$-set | $2^n$ | — |

### 🧮 Inclusion–Exclusion

$$|A\cup B\cup C| = |A|+|B|+|C|-|A\cap B|-|B\cap C|-|A\cap C|+|A\cap B\cap C|$$

General: $\left|\bigcup A_i\right| = \sum |A_i| - \sum |A_i\cap A_j| + \sum |A_i\cap A_j\cap A_k| - \cdots$

### 🔀 Derangements (nobody in own place)

$$D_n = n!\sum_{k=0}^{n}\frac{(-1)^k}{k!},\qquad D_n\approx\frac{n!}{e},\qquad P(\text{derangement})\to\frac1e\approx0.368$$

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| $D_n$ | 0 | 1 | 2 | 9 | 44 | 265 |

Recurrence: $D_n=(n-1)(D_{n-1}+D_{n-2})$.

### 🧰 Binomial identities

- $\sum_{k}\binom nk=2^n$ · $\sum_k(-1)^k\binom nk=0$ · $\sum_k k\binom nk=n2^{n-1}$
- Vandermonde: $\sum_i\binom mi\binom n{k-i}=\binom{m+n}{k}$
- Onto functions from an $m$-set to an $n$-set: $\sum_{k=0}^{n}(-1)^k\binom nk(n-k)^m$
- Pigeonhole: $n$ objects in $k$ boxes ⇒ some box has $\ge\lceil n/k\rceil$.

---

## 2. Probability foundations

### 📐 Axioms (Kolmogorov)

1. $P(A)\ge0$
2. $P(S)=1$
3. Mutually exclusive events: $P(A\cup B)=P(A)+P(B)$ (countable additivity in general)

### 🔧 Derived rules

| Rule | Formula |
|------|---------|
| Complement | $P(A^c)=1-P(A)$ |
| Addition | $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ |
| Three events | $P(A\cup B\cup C)=\sum P(A_i)-\sum P(A_i\cap A_j)+P(A\cap B\cap C)$ |
| Subset | $A\subseteq B\Rightarrow P(A)\le P(B)$ |
| Boole / union bound | $P\left(\bigcup A_i\right)\le\sum P(A_i)$ |
| Classical (equally likely) | $P(A)=\dfrac{\lvert A\rvert}{\lvert S\rvert}$ |
| De Morgan | $P((A\cup B)^c)=P(A^c\cap B^c)$ |
| "At least one" | $1-P(\text{none})$ — **always try complement first** |

### 🎲 Classical sample spaces to know cold

| Experiment | Size of sample space |
|------------|:--:|
| $n$ coin tosses | $2^n$ |
| $n$ dice | $6^n$ |
| 2 dice | 36 |
| 5-card poker hands | $\binom{52}{5}=2{,}598{,}960$ |
| Random permutation of $n$ items | $n!$ |

**Two dice — sum distribution (memorise):**

| Sum | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Ways | 1 | 2 | 3 | 4 | 5 | **6** | 5 | 4 | 3 | 2 | 1 |

**Cards:** 52 = 4 suits × 13 ranks · 12 face cards · 4 aces · 26 red / 26 black.

### 📏 Geometric probability

When outcomes are uniform over a region: $P=\dfrac{\text{favourable length/area}}{\text{total length/area}}$.
Meeting problem (two people arrive uniformly in 1 hour, wait 15 min): $1-\left(\tfrac34\right)^2=\tfrac7{16}$.

---

## 3. Conditional probability, independence, Bayes

### 🔗 Conditional probability

$$P(A\mid B)=\frac{P(A\cap B)}{P(B)},\quad P(B)>0$$

**Multiplication rule:** $P(A\cap B)=P(A)\,P(B\mid A)$

**Chain rule:** $P(A_1\cap A_2\cap\cdots\cap A_n)=P(A_1)\,P(A_2\mid A_1)\,P(A_3\mid A_1A_2)\cdots$

### 🔓 Independence

| Concept | Condition |
|---------|-----------|
| $A,B$ independent | $P(A\cap B)=P(A)P(B)\iff P(A\mid B)=P(A)$ |
| Pairwise independent | Every pair satisfies the product rule |
| **Mutually** independent (n events) | Product rule for **every** sub-collection ($2^n-n-1$ conditions) |
| Conditional independence | $P(A\cap B\mid C)=P(A\mid C)P(B\mid C)$ |

> [!WARNING]
> **Mutually exclusive ≠ independent.** If $P(A),P(B)>0$ and $A\cap B=\emptyset$, then $P(A\cap B)=0\ne P(A)P(B)$ → they are **dependent**.
> **Pairwise independent ≠ mutually independent.**
> If $A,B$ independent, so are $(A,B^c)$, $(A^c,B)$, $(A^c,B^c)$.

### 🌳 Total probability & Bayes

If $B_1,\dots,B_n$ partition $S$ (disjoint, exhaustive):

$$P(A)=\sum_{i=1}^{n}P(A\mid B_i)\,P(B_i)\qquad\textbf{(Total Probability)}$$

$$P(B_k\mid A)=\frac{P(A\mid B_k)\,P(B_k)}{\sum_i P(A\mid B_i)\,P(B_i)}\qquad\textbf{(Bayes)}$$

```
                 ┌── P(A|B1) ──► A    →  P(B1)·P(A|B1)
        P(B1) ───┤
       ┌─────────┘
 START ┤  P(B2) ─── P(A|B2) ──► A    →  P(B2)·P(A|B2)
       └─────────┐
        P(B3) ───┴── P(A|B3) ──► A    →  P(B3)·P(A|B3)

 P(A)      = sum of all branch products ending in A
 P(Bk | A) = (branch k product) / P(A)
```

### 🧠 Bayes in 4 steps

1. **Name** the hypotheses $B_i$ (the "causes") and the evidence $A$.
2. **List** priors $P(B_i)$ and likelihoods $P(A\mid B_i)$.
3. **Multiply** along each branch; **add** to get $P(A)$.
4. **Divide** the branch of interest by $P(A)$.

**Odds form:** posterior odds = prior odds × likelihood ratio.

### 🧩 Classic puzzles

| Puzzle | Answer | Why |
|--------|:------:|-----|
| Two children, "at least one boy" → both boys | $\tfrac13$ | Outcomes BB, BG, GB equally likely |
| Two children, "the elder is a boy" → both boys | $\tfrac12$ | Only BB, BG remain |
| Monty Hall — switch | $\tfrac23$ | Staying wins only if first pick was right ($\tfrac13$) |
| Birthday — $\ge2$ share in group of $n$ | $1-\prod_{i=0}^{n-1}\left(1-\tfrac i{365}\right)$ | $n=23\Rightarrow\approx0.507$; $n\approx1.177\sqrt{365}$ for 50% |
| Rare disease + test | Posterior is often small | Base rate dominates (see Example 1) |

---

## 4. Descriptive statistics

### 📍 Measures of central tendency

| Measure | Definition | Notes |
|---------|-----------|-------|
| **Mean** | $\bar x=\dfrac{\sum x_i}{n}$ | Uses every value; **sensitive to outliers** |
| **Median** | Middle value of sorted data (avg of two middles if $n$ even) | **Robust** to outliers |
| **Mode** | Most frequent value | Can be none, one or many |
| Weighted mean | $\dfrac{\sum w_ix_i}{\sum w_i}$ | — |
| Combined mean | $\dfrac{n_1\bar x_1+n_2\bar x_2}{n_1+n_2}$ | — |
| Means inequality | $AM\ge GM\ge HM$ (positive data; equality iff all equal) | $GM=\sqrt{AM\cdot HM}$ for two numbers |

**Grouped data** (class width $h$, lower limit $L$, cumulative freq before class $F$, class freq $f$):

$$\text{Median}=L+\frac{N/2-F}{f}\,h\qquad\text{Mode}=L+\frac{f_1-f_0}{2f_1-f_0-f_2}\,h$$

($f_1$ = modal class frequency, $f_0,f_2$ = frequencies before/after it.)

### 📐 Measures of dispersion

| Measure | Formula |
|---------|---------|
| Range | $\max-\min$ |
| IQR | $Q_3-Q_1$ |
| **Variance (population)** | $\sigma^2=\dfrac{1}{n}\sum(x_i-\mu)^2=\dfrac{\sum x_i^2}{n}-\mu^2$ |
| **Variance (sample)** | $s^2=\dfrac{1}{n-1}\sum(x_i-\bar x)^2$ |
| **Standard deviation** | $\sigma=\sqrt{\sigma^2}$ |
| Mean absolute deviation | $\dfrac1n\sum\lvert x_i-\bar x\rvert$ |
| Coefficient of variation | $CV=\dfrac{\sigma}{\mu}\times100\%$ (unit-free) |

### ⚙️ Effect of transformations — **high-frequency GATE trap**

For $y_i=a x_i+b$:

| | Mean | Variance | SD | Median / Mode |
|--|:--:|:--:|:--:|:--:|
| Result | $a\bar x+b$ | $a^2\sigma^2$ | $\lvert a\rvert\sigma$ | $a(\cdot)+b$ |

➡️ **Adding a constant never changes variance/SD/range/IQR.** Multiplying by $a$ scales SD by $\lvert a\rvert$ and variance by $a^2$.

### 🔬 Power tricks

| Trick | Result |
|-------|--------|
| Sum of deviations from mean | $\sum(x_i-\bar x)=0$ |
| $\sum(x_i-c)^2$ is minimised at | $c=\bar x$ (the **mean**) |
| $\sum\lvert x_i-c\rvert$ is minimised at | $c=$ **median** |
| First $n$ natural numbers | mean $=\dfrac{n+1}{2}$, variance $=\dfrac{n^2-1}{12}$ |
| Add a new value equal to the mean | mean unchanged, new variance $=\dfrac{n}{n+1}\sigma^2$ |
| $E[X^2]$ in terms of data | $\sigma^2+\mu^2$ |
| Combined variance | $\sigma^2=\dfrac{n_1(\sigma_1^2+d_1^2)+n_2(\sigma_2^2+d_2^2)}{n_1+n_2},\ d_i=\bar x_i-\bar x$ |
| Remove one value $v$ | new mean $=\dfrac{n\bar x-v}{n-1}$ |

### 📉 Shape & skewness

```
 Right (positive) skew        Symmetric            Left (negative) skew
   mode < median < mean     mean = median = mode    mean < median < mode
        ▂▅█▇▅▃▂▁▁▁▁           ▁▃▅▇█▇▅▃▁              ▁▁▁▁▂▃▅▇█▅▂
```

- **Empirical relation** (moderately skewed): $\text{Mode}\approx3\,\text{Median}-2\,\text{Mean}$
- Pearson skewness: $\dfrac{\text{Mean}-\text{Mode}}{\sigma}$ · Bowley: $\dfrac{Q_3+Q_1-2\,\text{Median}}{Q_3-Q_1}$
- Kurtosis of Normal $=3$ (excess kurtosis $0$).

### 🧪 Frequency-table method

| $x$ | $f$ | $fx$ | $fx^2$ |
|--|--|--|--|
| … | … | … | … |

$\mu=\dfrac{\sum fx}{\sum f}$, $\ \sigma^2=\dfrac{\sum fx^2}{\sum f}-\mu^2$.
Shortcut: shift origin to an assumed mean $A$ and scale by step $h$: $u=\frac{x-A}{h}$, then $\mu=A+h\bar u$, $\sigma=h\,\sigma_u$.

---

## 5. Random variables

A **random variable** is a function $X:S\to\mathbb R$.

| | Discrete | Continuous |
|--|---------|-----------|
| Describes by | PMF $p(x)=P(X=x)$ | PDF $f(x)$ |
| Conditions | $p(x)\ge0,\ \sum p=1$ | $f(x)\ge0,\ \int_{-\infty}^{\infty}f=1$ |
| $P(X=a)$ | $p(a)$ | **0** |
| $P(a\le X\le b)$ | $\sum_{a}^{b}p(x)$ | $\int_a^b f(x)\,dx$ |
| CDF $F(x)=P(X\le x)$ | step function | $\int_{-\infty}^{x}f$, and $f=F'$ |

**CDF properties:** non-decreasing · right-continuous · $F(-\infty)=0$, $F(\infty)=1$ · $P(a<X\le b)=F(b)-F(a)$.

> [!NOTE]
> For continuous $X$: $P(X<a)=P(X\le a)$ — strict vs non-strict inequalities **do not matter**. For discrete $X$ they **do**.

### 🎯 Expectation

$$E[X]=\sum x\,p(x)\quad\text{or}\quad\int x f(x)\,dx,\qquad E[g(X)]=\sum g(x)p(x)\ \text{or}\ \int g(x)f(x)\,dx$$

| Property | Statement |
|----------|-----------|
| Linearity | $E[aX+b]=aE[X]+b$; $E[X+Y]=E[X]+E[Y]$ **always (no independence needed)** |
| Product | $E[XY]=E[X]E[Y]$ **if independent** |
| Tail-sum (non-neg. integer) | $E[X]=\sum_{k\ge1}P(X\ge k)$ |
| Tail-integral (non-neg. continuous) | $E[X]=\int_0^\infty P(X>t)\,dt$ |
| Jensen | $E[X^2]\ge(E[X])^2$ |
| Law of total expectation | $E[X]=E\big[E[X\mid Y]\big]$ |

### 📏 Variance

$$\operatorname{Var}(X)=E[X^2]-(E[X])^2=E[(X-\mu)^2]\ \ge0$$

| Property | Statement |
|----------|-----------|
| Scaling | $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$ |
| Sum | $\operatorname{Var}(X\pm Y)=\operatorname{Var}X+\operatorname{Var}Y\pm2\operatorname{Cov}(X,Y)$ |
| Independent | $\operatorname{Var}(X\pm Y)=\operatorname{Var}X+\operatorname{Var}Y$ (**both signs add**) |
| Total variance | $\operatorname{Var}(X)=E[\operatorname{Var}(X\mid Y)]+\operatorname{Var}(E[X\mid Y])$ |
| Constant | $\operatorname{Var}(c)=0$ |

### 🪄 Indicator-variable technique (the hero of "expected number of …")

$I_A=1$ if event $A$ occurs, else $0$. Then $E[I_A]=P(A)$ and $\operatorname{Var}(I_A)=P(A)(1-P(A))$.

To find $E[\text{count}]$: write count $=\sum I_i$, so $E[\text{count}]=\sum P(A_i)$ — **no independence required**.

### 🧬 Moment generating function (MGF)

$$M_X(t)=E[e^{tX}],\qquad E[X^n]=M_X^{(n)}(0)$$

- Independent $X,Y$: $M_{X+Y}(t)=M_X(t)M_Y(t)$.
- $M_{aX+b}(t)=e^{bt}M_X(at)$.
- MGF uniquely identifies the distribution.

### 🔄 Min / Max of independent variables

$$P(\max\le t)=\prod F_i(t),\qquad P(\min>t)=\prod\big(1-F_i(t)\big)$$

### 🔁 Change of variable (monotone $Y=g(X)$)

$$f_Y(y)=f_X\big(g^{-1}(y)\big)\left|\frac{d\,g^{-1}(y)}{dy}\right|$$

### 📌 Mean, median, mode of a distribution

- Mean: $E[X]$ · Median: $m$ with $F(m)=\tfrac12$ · Mode: argmax of $p$ or $f$.
- For a **continuous** distribution: median solves $\int_{-\infty}^m f=\tfrac12$.

---

## 6. Discrete distributions

### 🗺️ Which distribution? (decision map)

```mermaid
flowchart TD
    A["What are you counting or measuring?"] --> B{"Discrete or continuous?"}
    B -->|Discrete| C{"What is random?"}
    B -->|Continuous| H{"Shape or story?"}
    C -->|"Successes in n independent trials"| D["Binomial n,p"]
    C -->|"Successes in n draws WITHOUT replacement"| E["Hypergeometric"]
    C -->|"Trials until FIRST success"| F["Geometric p"]
    C -->|"Trials until r-th success"| G["Negative Binomial r,p"]
    C -->|"Rare events in fixed time or space"| P["Poisson lambda"]
    H -->|"All values equally likely"| U["Uniform a,b"]
    H -->|"Waiting time, memoryless"| X["Exponential lambda"]
    H -->|"Bell curve, sums, averages, errors"| N["Normal mu, sigma squared"]
```

### 🔗 How they connect

```mermaid
flowchart LR
    Bern["Bernoulli p"] -->|"sum of n"| Bin["Binomial n,p"]
    Bin -->|"n large, p small, np = lambda"| Poi["Poisson lambda"]
    Bin -->|"n large, npq large"| Nor["Normal"]
    Poi -->|"lambda large"| Nor
    Bern -->|"trials until first success"| Geo["Geometric"]
    Geo -->|"continuous analogue"| Exp["Exponential"]
    Poi -->|"gaps between events"| Exp
    Exp -->|"sum of n"| Gam["Gamma / Erlang"]
```

### 📋 Master table (with $q=1-p$)

| Distribution | PMF | Mean | Variance | MGF |
|--------------|-----|:----:|:--------:|-----|
| **Discrete Uniform** on $\{1,\dots,n\}$ | $\dfrac1n$ | $\dfrac{n+1}{2}$ | $\dfrac{n^2-1}{12}$ | — |
| **Bernoulli**$(p)$ | $p^xq^{1-x},\ x\in\{0,1\}$ | $p$ | $pq$ | $q+pe^t$ |
| **Binomial**$(n,p)$ | $\binom nk p^kq^{n-k}$ | $np$ | $npq$ | $(q+pe^t)^n$ |
| **Geometric**$(p)$ — trials | $q^{k-1}p,\ k\ge1$ | $\dfrac1p$ | $\dfrac{q}{p^2}$ | $\dfrac{pe^t}{1-qe^t}$ |
| **Negative Binomial**$(r,p)$ — trials | $\binom{k-1}{r-1}p^rq^{k-r},\ k\ge r$ | $\dfrac rp$ | $\dfrac{rq}{p^2}$ | $\left(\dfrac{pe^t}{1-qe^t}\right)^r$ |
| **Hypergeometric**$(N,K,n)$ | $\dfrac{\binom Kk\binom{N-K}{n-k}}{\binom Nn}$ | $\dfrac{nK}{N}$ | $n\dfrac KN\dfrac{N-K}{N}\dfrac{N-n}{N-1}$ | — |
| **Poisson**$(\lambda)$ | $\dfrac{e^{-\lambda}\lambda^k}{k!}$ | $\lambda$ | $\lambda$ | $e^{\lambda(e^t-1)}$ |

### 🔵 Binomial — deep notes

- Fixed $n$, independent trials, same $p$, two outcomes; $X$ = number of successes.
- $X=\sum I_i$ ⇒ $E=np$, $\operatorname{Var}=npq$ (**variance < mean**, max variance at $p=\tfrac12$).
- Mode $=\lfloor(n+1)p\rfloor$ (if $(n+1)p$ is an integer, both $(n+1)p$ and $(n+1)p-1$).
- Recurrence: $\dfrac{P(k+1)}{P(k)}=\dfrac{(n-k)\,p}{(k+1)\,q}$.
- Additivity: $\text{Bin}(n_1,p)+\text{Bin}(n_2,p)=\text{Bin}(n_1+n_2,p)$ (independent, **same $p$**).
- $P(\text{at least one success})=1-q^n$.
- Symmetric when $p=\tfrac12$: $P(k)=P(n-k)$.

### 🟢 Geometric — deep notes

- Counts **trials** up to and including the first success. $P(X>k)=q^k$.
- **Memoryless:** $P(X>m+n\mid X>m)=P(X>n)$ (only discrete memoryless law).
- Variant "failures before first success" $Y=X-1$: mean $\dfrac qp$, variance $\dfrac{q}{p^2}$. **Read the question to see which version.**

### 🟣 Hypergeometric

- Draws **without replacement** from a finite population. Trials are dependent.
- If $N\gg n$, it behaves like $\text{Bin}\!\left(n,\tfrac KN\right)$.

### 🟠 Poisson — deep notes

- Counts events in an interval, events independent, constant average rate; **mean = variance = $\lambda$**.
- Ratio: $\dfrac{P(k+1)}{P(k)}=\dfrac{\lambda}{k+1}$ ⇒ mode $=\lfloor\lambda\rfloor$ (if $\lambda$ integer: $\lambda$ and $\lambda-1$).
- **Additivity:** independent $\text{Poi}(\lambda_1)+\text{Poi}(\lambda_2)=\text{Poi}(\lambda_1+\lambda_2)$.
- **Rate scaling:** rate $r$ per unit time ⇒ in time $t$, $\lambda=rt$.
- **Binomial → Poisson:** $n\to\infty,\ p\to0,\ np=\lambda$ fixed.
- **Splitting (thinning):** each event kept independently w.p. $p$ ⇒ kept events $\sim\text{Poi}(\lambda p)$.
- **Conditioning:** $X\sim\text{Poi}(\lambda_1),Y\sim\text{Poi}(\lambda_2)$ independent ⇒ $X\mid X+Y=n\ \sim\ \text{Bin}\!\left(n,\tfrac{\lambda_1}{\lambda_1+\lambda_2}\right)$.
- $P(X=0)=e^{-\lambda}$ · $P(X\ge1)=1-e^{-\lambda}$.

---

## 7. Continuous distributions

### 🟦 Uniform $U(a,b)$

$$f(x)=\frac1{b-a},\ a\le x\le b\qquad F(x)=\frac{x-a}{b-a}$$

| Mean | Variance | MGF |
|:--:|:--:|:--:|
| $\dfrac{a+b}{2}$ | $\dfrac{(b-a)^2}{12}$ | $\dfrac{e^{tb}-e^{ta}}{t(b-a)}$ |

- $P(c<X<d)=\dfrac{d-c}{b-a}$ (length ratio). $U(0,1)$: mean $\tfrac12$, variance $\tfrac1{12}$.
- Median = mean = $\frac{a+b}{2}$; no unique mode.

### 🟥 Exponential $\text{Exp}(\lambda)$ (rate $\lambda$)

$$f(x)=\lambda e^{-\lambda x},\ x\ge0\qquad F(x)=1-e^{-\lambda x}\qquad P(X>x)=e^{-\lambda x}$$

| Mean | Variance | Median | MGF | $E[X^n]$ |
|:--:|:--:|:--:|:--:|:--:|
| $\dfrac1\lambda$ | $\dfrac1{\lambda^2}$ | $\dfrac{\ln2}{\lambda}$ | $\dfrac{\lambda}{\lambda-t},\ t<\lambda$ | $\dfrac{n!}{\lambda^n}$ |

- **Memoryless:** $P(X>s+t\mid X>s)=P(X>t)=e^{-\lambda t}$ (only continuous memoryless law). Constant hazard rate $\lambda$.
- Independent $X_i\sim\text{Exp}(\lambda_i)$: $\min X_i\sim\text{Exp}\!\left(\sum\lambda_i\right)$; $P(X_1<X_2)=\dfrac{\lambda_1}{\lambda_1+\lambda_2}$.
- Sum of $n$ iid $\text{Exp}(\lambda)$ = Erlang/Gamma$(n,\lambda)$: mean $\frac n\lambda$, variance $\frac n{\lambda^2}$.
- **Poisson process of rate $\lambda$:** arrivals in time $t$ ~ $\text{Poi}(\lambda t)$; inter-arrival times ~ $\text{Exp}(\lambda)$.
- ⚠️ Some books use **mean** $\theta=1/\lambda$ as the parameter. Check which.

### 🟩 Normal $N(\mu,\sigma^2)$

$$f(x)=\frac1{\sigma\sqrt{2\pi}}\,e^{-\frac{(x-\mu)^2}{2\sigma^2}},\quad -\infty<x<\infty,\qquad M(t)=e^{\mu t+\frac{\sigma^2t^2}2}$$

```
                    ┃
                 ▄▅▇█▇▅▄
              ▃▆█████████▆▃
           ▂▅█████████████████▅▂
      ▁▃▆█████████████████████████▆▃▁
  ━━━┻━━━━━━┻━━━━━━┻━━━━━━┻━━━━━━┻━━━━━━┻━━━
    μ−3σ   μ−2σ   μ−σ     μ     μ+σ   μ+2σ  μ+3σ
              └──── 68.27% ────┘
        └────────── 95.45% ──────────┘
   └───────────────── 99.73% ────────────────┘
```

| Fact | Value |
|------|-------|
| Mean = Median = Mode | $\mu$ |
| Variance | $\sigma^2$ (**second parameter is variance, not SD**) |
| Symmetry | about $\mu$; odd central moments $=0$; $E[(X-\mu)^4]=3\sigma^4$ |
| Peak height | $\dfrac1{\sigma\sqrt{2\pi}}$ |
| Inflection points | $\mu\pm\sigma$ |
| Linear transform | $aX+b\sim N(a\mu+b,\ a^2\sigma^2)$ |
| Sum (independent) | $X+Y\sim N(\mu_1+\mu_2,\ \sigma_1^2+\sigma_2^2)$; $X-Y\sim N(\mu_1-\mu_2,\ \sigma_1^2+\sigma_2^2)$ |
| Standardise | $Z=\dfrac{X-\mu}{\sigma}\sim N(0,1)$ |
| Symmetry of $\Phi$ | $\Phi(-z)=1-\Phi(z)$ |
| Rule | $P(\lvert Z\rvert\le1)=0.6827,\ P(\lvert Z\rvert\le2)=0.9545,\ P(\lvert Z\rvert\le3)=0.9973$ |

**Standard Normal CDF — values to memorise**

| $z$ | 0 | 0.5 | 1 | 1.28 | 1.645 | 1.96 | 2 | 2.33 | 2.576 | 3 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| $\Phi(z)$ | 0.5000 | 0.6915 | 0.8413 | 0.9000 | 0.9500 | 0.9750 | 0.9772 | 0.9900 | 0.9950 | 0.9987 |

**Procedure:** (1) identify $\mu,\sigma$ (take square root of variance!) → (2) convert to $z$ → (3) use $\Phi$ and symmetry → (4) $P(a<X<b)=\Phi(z_b)-\Phi(z_a)$.

### 🔢 Handy integrals

$$\int_0^\infty x^ne^{-\lambda x}dx=\frac{n!}{\lambda^{n+1}},\qquad\Gamma(n)=(n-1)!,\qquad\int_{-\infty}^\infty e^{-x^2/2}dx=\sqrt{2\pi}$$

---

## 8. Joint distributions, covariance, correlation, regression

| Concept | Discrete | Continuous |
|---------|----------|-----------|
| Joint | $p(x,y)$ | $f(x,y)$ |
| Marginal of $X$ | $p_X(x)=\sum_y p(x,y)$ | $f_X(x)=\int f(x,y)\,dy$ |
| Conditional | $p(x\mid y)=\dfrac{p(x,y)}{p_Y(y)}$ | $f(x\mid y)=\dfrac{f(x,y)}{f_Y(y)}$ |
| Independent iff | $p(x,y)=p_X(x)p_Y(y)\ \forall x,y$ | $f(x,y)=f_X(x)f_Y(y)$ (support must be a rectangle) |
| $E[g(X,Y)]$ | $\sum\sum g\,p$ | $\iint g\,f$ |

### 🤝 Covariance & correlation

$$\operatorname{Cov}(X,Y)=E[XY]-E[X]E[Y],\qquad\rho=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}\in[-1,1]$$

| Property | Statement |
|----------|-----------|
| Bilinear | $\operatorname{Cov}(aX+b,cY+d)=ac\operatorname{Cov}(X,Y)$ |
| Self | $\operatorname{Cov}(X,X)=\operatorname{Var}X$ |
| $\lvert\rho\rvert=1$ | $Y=aX+b$ exactly (sign of $\rho$ = sign of $a$) |
| Independent ⇒ uncorrelated | ✅ |
| Uncorrelated ⇒ independent | ❌ (e.g. $X\sim U(-1,1),\ Y=X^2$: $\operatorname{Cov}=E[X^3]-0=0$ but $Y$ depends on $X$) |
| Linear combos | $\operatorname{Var}(aX+bY)=a^2\operatorname{Var}X+b^2\operatorname{Var}Y+2ab\operatorname{Cov}$ |

### 📈 Linear regression

| Line | Equation | Coefficient |
|------|----------|-------------|
| $Y$ on $X$ | $y-\bar y=b_{yx}(x-\bar x)$ | $b_{yx}=\dfrac{\operatorname{Cov}}{\sigma_x^2}=\rho\dfrac{\sigma_y}{\sigma_x}$ |
| $X$ on $Y$ | $x-\bar x=b_{xy}(y-\bar y)$ | $b_{xy}=\dfrac{\operatorname{Cov}}{\sigma_y^2}=\rho\dfrac{\sigma_x}{\sigma_y}$ |

- $\rho^2=b_{yx}\cdot b_{xy}$ and $\rho$ has the **same sign** as both coefficients.
- Both lines pass through $(\bar x,\bar y)$ — solve them simultaneously to get the means.
- $\dfrac{b_{yx}+b_{xy}}{2}\ge\rho$ · If $\rho=\pm1$ the lines coincide · If $\rho=0$ they are perpendicular (parallel to the axes).
- $b_{yx}b_{xy}\le1$ always.

### 🎰 Multinomial

$$P(N_1=n_1,\dots,N_k=n_k)=\frac{n!}{n_1!\cdots n_k!}\,p_1^{n_1}\cdots p_k^{n_k},\qquad\operatorname{Cov}(N_i,N_j)=-np_ip_j$$

---

## 9. Inequalities & limit theorems

| Result | Statement | Conditions |
|--------|-----------|-----------|
| **Markov** | $P(X\ge a)\le\dfrac{E[X]}{a}$ | $X\ge0,\ a>0$ |
| **Chebyshev** | $P(\lvert X-\mu\rvert\ge k\sigma)\le\dfrac1{k^2}$ &nbsp;or&nbsp; $P(\lvert X-\mu\rvert\ge\varepsilon)\le\dfrac{\sigma^2}{\varepsilon^2}$ | any distribution with finite variance |
| **Weak LLN** | $\bar X_n\to\mu$ in probability | iid, finite mean |
| **CLT** | $\dfrac{\bar X_n-\mu}{\sigma/\sqrt n}\to N(0,1)$ | iid, finite variance |

**Chebyshev guarantees (min. probability inside $\mu\pm k\sigma$):**

| $k$ | 1.5 | 2 | 3 | 4 |
|:--:|:--:|:--:|:--:|:--:|
| at least | 55.6% | **75%** | **88.9%** | 93.75% |

### 🧮 CLT toolkit

- Sum $S_n=\sum X_i$ of iid: $E=n\mu$, $\operatorname{Var}=n\sigma^2$ ⇒ $S_n\approx N(n\mu,n\sigma^2)$.
- Sample mean: $E[\bar X]=\mu$, $\operatorname{Var}=\dfrac{\sigma^2}{n}$, standard error $=\dfrac{\sigma}{\sqrt n}$.
- **Normal approximation to Binomial:** $\text{Bin}(n,p)\approx N(np,npq)$ when $np,nq\gtrsim10$. Use continuity correction:
  $P(X\le k)\approx\Phi\!\left(\dfrac{k+0.5-np}{\sqrt{npq}}\right)$.
- Poisson with large $\lambda$: $\approx N(\lambda,\lambda)$.

---

## 10. CSE power-ups

> Questions in GATE love **probability inside algorithms, hashing and networks**. These are the recurring results.

### 🗃️ Hashing (simple uniform hashing, $n$ keys, $m$ slots, load $\alpha=n/m$)

| Quantity | Result |
|----------|--------|
| P(no collision) | $\prod_{i=0}^{n-1}\left(1-\dfrac im\right)\approx e^{-n(n-1)/2m}$ |
| Expected colliding pairs | $\dbinom n2\dfrac1m$ |
| Keys for 50% collision chance | $n\approx1.177\sqrt m$ |
| Expected empty slots | $m\left(1-\dfrac1m\right)^n\approx me^{-\alpha}$ |
| Chaining: expected chain length | $\alpha$ |
| Chaining: unsuccessful / successful search | $\Theta(1+\alpha)$; $\approx1+\dfrac\alpha2$ |
| Open addressing: unsuccessful probes | $\le\dfrac1{1-\alpha}$ |
| Open addressing: successful probes | $\le\dfrac1\alpha\ln\dfrac1{1-\alpha}$ |

### 🎫 Coupon collector

Expected draws to see all $n$ types: $E=n\,H_n\approx n\ln n+0.577n$, where $H_n=1+\frac12+\cdots+\frac1n$.
Die (n=6): $6H_6=14.7$.

### 🔀 Random permutations & algorithms

| Quantity (random permutation of $n$) | Expected value |
|--------------------------------------|:--------------:|
| Number of **inversions** | $\dfrac{n(n-1)}{4}$ |
| Number of **fixed points** | $1$ (for any $n\ge1$) |
| Number of **cycles** | $H_n$ |
| Left-to-right **maxima** (records) | $H_n$ |
| Randomized **quicksort** comparisons | $2(n+1)H_n-4n\approx2n\ln n\approx1.39\,n\log_2n$ |
| Random BST: depth of a typical node | $\approx2\ln n=O(\log n)$ |
| Linear search, target equally likely anywhere | $\dfrac{n+1}{2}$ comparisons |

**Randomized pivot:** each rank is the pivot w.p. $\frac1n$; pair $(i,j)$ is compared iff one of them is the first pivot chosen among ranks $i..j$ ⇒ $P=\frac{2}{j-i+1}$.

**Error reduction (Monte Carlo):** one-sided error $\le\tfrac12$, repeat $k$ times independently ⇒ error $\le2^{-k}$.

### 🪙 Waiting times for coin patterns (fair coin)

| Pattern | Expected tosses |
|---------|:--:|
| H | 2 |
| HT | 4 |
| HH | 6 |
| HHH | 14 |

### 📡 Networks — ALOHA

$n$ stations, each transmits w.p. $p$ per slot: $P(\text{success})=np(1-p)^{n-1}$, maximised at $p=\frac1n$ → $\to\frac1e\approx0.368$ (slotted). Pure ALOHA max $=\frac1{2e}\approx0.184$.

### 🛠️ Reliability

- Series: $\prod p_i$ · Parallel: $1-\prod(1-p_i)$ · $k$-out-of-$n$ identical: $\sum_{j\ge k}\binom njp^jq^{n-j}$.

### 🔢 Random bit strings

$n$ random bits: $P(k\text{ ones})=\dfrac{\binom nk}{2^n}$; expected ones $=\dfrac n2$; parity is even/odd w.p. $\frac12$ each.

---

## 11. Worked examples

<details>
<summary><b>Example 1 — Bayes (disease test)</b></summary>

Prevalence 1%, test detects disease 99% of the time, false-positive rate 5%. Find $P(D\mid +)$.

$P(+)=0.99(0.01)+0.05(0.99)=0.0099+0.0495=0.0594$

$P(D\mid+)=\dfrac{0.0099}{0.0594}=\dfrac16\approx0.167$ — low because the disease is rare.
</details>

<details>
<summary><b>Example 2 — Conditional probability with dice</b></summary>

Two dice, $P(\text{sum}=7\mid\text{at least one die shows }4)$.

At least one 4: $36-25=11$ outcomes. Sum 7 with a 4: $(4,3),(3,4)$ → 2. Answer $\dfrac2{11}$.
</details>

<details>
<summary><b>Example 3 — Binomial</b></summary>

10 fair tosses: $P(\text{exactly 3 heads})=\dfrac{\binom{10}3}{2^{10}}=\dfrac{120}{1024}=\dfrac{15}{128}\approx0.117$; $P(\text{at least 1 head})=1-\dfrac1{1024}$.
</details>

<details>
<summary><b>Example 4 — Poisson</b></summary>

Calls arrive at 3 per minute. $P(\text{none in a minute})=e^{-3}\approx0.0498$.
$P(\ge2)=1-e^{-3}(1+3)=1-4e^{-3}\approx0.801$.
</details>

<details>
<summary><b>Example 5 — Exponential memoryless</b></summary>

Lifetime mean 10 h ⇒ $\lambda=0.1$. $P(X>15\mid X>5)=P(X>10)=e^{-1}\approx0.368$.
</details>

<details>
<summary><b>Example 6 — Normal</b></summary>

$X\sim N(50,100)$ so $\sigma=10$. $P(40<X<60)=\Phi(1)-\Phi(-1)=2(0.8413)-1=0.6826$.
</details>

<details>
<summary><b>Example 7 — Linear transformation</b></summary>

$E[X]=5,\ \operatorname{Var}X=4$, $Y=3X-2$: $E[Y]=13$, $\operatorname{Var}Y=9\cdot4=36$, $\sigma_Y=6$.
</details>

<details>
<summary><b>Example 8 — Fair die</b></summary>

$E[X]=\frac{1+\dots+6}{6}=3.5$, $E[X^2]=\frac{91}{6}$, $\operatorname{Var}=\frac{91}6-\frac{49}4=\frac{35}{12}\approx2.917$ (matches $\frac{n^2-1}{12}$).
</details>

<details>
<summary><b>Example 9 — Coupon collector (die)</b></summary>

Rolls to see all six faces: $6\left(1+\frac12+\frac13+\frac14+\frac15+\frac16\right)=6(2.45)=14.7$.
</details>

<details>
<summary><b>Example 10 — Hash collision</b></summary>

3 keys, 10 slots: $P(\text{no collision})=\frac{9}{10}\cdot\frac{8}{10}=0.72$, so $P(\text{collision})=0.28$.
</details>

<details>
<summary><b>Example 11 — Descriptive stats</b></summary>

Data $2,3,3,4,8$: mean $=4$, median $=3$, mode $=3$ (mean > median → right-skewed).
Deviations $-2,-1,-1,0,4$ ⇒ squares sum $=22$ ⇒ $\sigma^2=\frac{22}5=4.4$ (population), $s^2=\frac{22}4=5.5$ (sample).
</details>

<details>
<summary><b>Example 12 — Joint PMF</b></summary>

$p(0,0)=0.1,\ p(0,1)=0.2,\ p(1,0)=0.3,\ p(1,1)=0.4$.
Marginals: $P(X=1)=0.7$, $P(Y=1)=0.6$. $E[X]=0.7,\ E[Y]=0.6,\ E[XY]=P(1,1)=0.4$.
$\operatorname{Cov}=0.4-0.42=-0.02\ne0$ ⇒ **dependent** (also $p(0,0)=0.1\ne0.3\times0.4$).
</details>

<details>
<summary><b>Example 13 — Chebyshev</b></summary>

Mean 50, SD 5. Minimum probability that $X\in(40,60)$: $k=2$ ⇒ $\ge1-\frac14=0.75$.
</details>

<details>
<summary><b>Example 14 — Hat-check (indicator method)</b></summary>

$n$ people get random hats. $I_i=1$ if person $i$ gets own hat, $E[I_i]=\frac1n$. $E[\text{matches}]=n\cdot\frac1n=1$ for every $n$.
</details>

<details>
<summary><b>Example 15 — Geometric</b></summary>

$P(\text{first six on the 4th roll})=\left(\frac56\right)^3\frac16=\frac{125}{1296}\approx0.0965$. Expected rolls $=6$.
</details>

<details>
<summary><b>Example 16 — Variance of combination</b></summary>

Independent, $\operatorname{Var}X=3,\ \operatorname{Var}Y=4$. $\operatorname{Var}(2X-Y)=4(3)+1(4)=16$ (**variances add even with a minus sign**).
</details>

---

## 12. Trap vault

> [!CAUTION]
> Each line below has cost GATE aspirants marks. Re-read before every mock.

| # | ❌ Trap | ✅ Truth |
|:-:|--------|---------|
| 1 | Mutually exclusive = independent | Exclusive (non-zero prob.) ⇒ **dependent** |
| 2 | Pairwise independent = mutually independent | Not the same |
| 3 | $P(A\mid B)=P(B\mid A)$ | Related only by Bayes |
| 4 | Uncorrelated ⇒ independent | Only independent ⇒ uncorrelated |
| 5 | $E[X^2]=(E[X])^2$ | $E[X^2]=\operatorname{Var}+(E[X])^2$ |
| 6 | $\operatorname{Var}(X-Y)=\operatorname{Var}X-\operatorname{Var}Y$ | Independent: **add** |
| 7 | $\operatorname{Var}(aX)=a\operatorname{Var}X$ | $a^2\operatorname{Var}X$ |
| 8 | Adding a constant changes SD | SD/variance **unchanged** |
| 9 | $N(\mu,\sigma^2)$: plug $\sigma^2$ as SD | Take $\sqrt{\text{variance}}$ before standardising |
| 10 | Exponential parameter = mean | Rate $\lambda$; mean $=1/\lambda$ (check wording) |
| 11 | Geometric always counts trials | Two versions: trials vs failures |
| 12 | Binomial for no-replacement draws | Use **hypergeometric** |
| 13 | Poisson variance $\ne$ mean | Poisson: **mean = variance** |
| 14 | Binomial variance > mean | $npq<np$ |
| 15 | Continuous $P(X=a)>0$ | $=0$; $<$ and $\le$ are the same |
| 16 | Sample variance divides by $n$ | Sample: $n-1$; population: $n$ |
| 17 | Mean is always best centre | Outliers ⇒ median; $\sum\lvert x-c\rvert$ min at median |
| 18 | Skew direction: mean < median for right skew | Right skew: **mean > median > mode** |
| 19 | Forgetting a branch in the Bayes denominator | Denominator = sum over **all** branches |
| 20 | "Given at least one" vs "given a specific one" | Different conditioning sets (1/3 vs 1/2) |
| 21 | Memoryless for any distribution | Only **Geometric** and **Exponential** |
| 22 | Poisson approx for any Binomial | Needs $n$ large, $p$ small |
| 23 | Ignoring continuity correction | Use $\pm0.5$ when approximating discrete by Normal |
| 24 | "At least one" computed directly | Use complement $1-P(\text{none})$ |
| 25 | Normalising constant forgotten | Always check $\int f=1$ or $\sum p=1$ to find $k$ |
| 26 | Combined mean/variance by averaging variances | Include $d_i^2$ terms for variance |
| 27 | Adding events' probabilities that overlap | Subtract intersections (inclusion–exclusion) |
| 28 | $\text{Bin}(n_1,p_1)+\text{Bin}(n_2,p_2)$ is Binomial | Only if $p_1=p_2$ |

---

## 13. Practice set + answers

> Try each on paper first. Click to reveal.

**Q1.** A fair coin is tossed 4 times. $P(\text{exactly 2 heads})$?
<details><summary>Answer</summary>$\binom42/16=\dfrac38=0.375$</details>

**Q2.** $P(A)=0.4,\ P(B)=0.5,\ P(A\cup B)=0.7$. Find $P(A\mid B)$. Are $A,B$ independent?
<details><summary>Answer</summary>$P(A\cap B)=0.2$ ⇒ $P(A\mid B)=0.4=P(A)$; $P(A)P(B)=0.2$ ⇒ **independent**.</details>

**Q3.** Binomial with mean 6 and variance 4.2. Find $n,p$.
<details><summary>Answer</summary>$q=\frac{4.2}{6}=0.7,\ p=0.3,\ n=20$.</details>

**Q4.** Poisson with $P(X=1)=P(X=2)$. Find $P(X=0)$.
<details><summary>Answer</summary>$\lambda=\frac{\lambda^2}{2}\Rightarrow\lambda=2$; $P(0)=e^{-2}\approx0.135$.</details>

**Q5.** $f(x)=kx$ on $[0,2]$, zero elsewhere. Find $k$ and $E[X]$.
<details><summary>Answer</summary>$2k=1\Rightarrow k=\frac12$; $E[X]=\int_0^2\frac{x^2}2dx=\dfrac43$.</details>

**Q6.** $X\sim\text{Exp}$ with mean 5. Find $P(X>5)$ and $P(X>10\mid X>5)$.
<details><summary>Answer</summary>Both $=e^{-1}\approx0.368$ (memoryless).</details>

**Q7.** $X\sim U(0,10)$. Find $P(3<X<7)$ and $\operatorname{Var}X$.
<details><summary>Answer</summary>$0.4$; $\dfrac{100}{12}\approx8.33$.</details>

**Q8.** $X\sim N(100,225)$. Find $P(X>115)$. (Given $\Phi(1)=0.8413$)
<details><summary>Answer</summary>$\sigma=15$, $z=1$ ⇒ $1-0.8413=0.1587$.</details>

**Q9.** Mean of 5 numbers is 12. One number, 20, is removed. New mean?
<details><summary>Answer</summary>$\dfrac{60-20}{4}=10$.</details>

**Q10.** Variance of the first 10 natural numbers.
<details><summary>Answer</summary>$\dfrac{10^2-1}{12}=8.25$.</details>

**Q11.** Upper bound on $P(\lvert X-\mu\rvert\ge3\sigma)$ for any distribution.
<details><summary>Answer</summary>$\le\dfrac19$ (Chebyshev).</details>

**Q12.** $\operatorname{Var}X=9,\operatorname{Var}Y=16,\rho=0.5$. Find $\operatorname{Var}(X+Y)$ and $\operatorname{Var}(X-Y)$.
<details><summary>Answer</summary>$\operatorname{Cov}=0.5\cdot3\cdot4=6$; $\operatorname{Var}(X+Y)=25+12=37$; $\operatorname{Var}(X-Y)=25-12=13$.</details>

**Q13.** Geometric with $p=\frac13$. Find mean and variance.
<details><summary>Answer</summary>Mean $=3$; variance $=\dfrac{2/3}{1/9}=6$.</details>

**Q14.** Expected maximum of two fair dice.
<details><summary>Answer</summary>$P(\max=k)=\frac{2k-1}{36}$ ⇒ $E=\frac{2(91)-21}{36}=\dfrac{161}{36}\approx4.47$.</details>

**Q15.** Regression coefficients $b_{yx}=0.4$ and $b_{xy}=0.9$. Find $\rho$.
<details><summary>Answer</summary>$\rho^2=0.36\Rightarrow\rho=+0.6$ (same sign as the coefficients).</details>

**Q16.** Urn A: 3 red, 2 blue. Urn B: 1 red, 4 blue. An urn is chosen at random and a red ball is drawn. $P(\text{urn A})$?
<details><summary>Answer</summary>$\dfrac{\frac12\cdot\frac35}{\frac12\cdot\frac35+\frac12\cdot\frac15}=\dfrac{3}{4}$.</details>

**Q17.** Slotted ALOHA, 2 stations, each transmits w.p. 0.5. $P(\text{success in a slot})$?
<details><summary>Answer</summary>$2(0.5)(0.5)=0.5$.</details>

**Q18.** Expected number of inversions in a random permutation of 5 elements.
<details><summary>Answer</summary>$\dfrac{5\cdot4}{4}=5$.</details>

**Q19.** $X\sim\text{Poi}(2),\ Y\sim\text{Poi}(3)$ independent. Find $P(X+Y=0)$, $E[X+Y]$ and $\operatorname{Var}(X+Y)$.
<details><summary>Answer</summary>$X+Y\sim\text{Poi}(5)$: $P=e^{-5}$; mean $=5$; variance $=5$.</details>

**Q20.** Two groups of equal size, means 10 and 20, each with variance 4. Combined mean and variance?
<details><summary>Answer</summary>Mean $=15$; $d=\pm5$; variance $=4+25=29$.</details>

---

## 14. One-page formula sheet

### 🔴 Probability

$P(A\cup B)=P(A)+P(B)-P(A\cap B)$ · $P(A\mid B)=\frac{P(A\cap B)}{P(B)}$ · Independent: $P(A\cap B)=P(A)P(B)$
Total: $P(A)=\sum P(A\mid B_i)P(B_i)$ · Bayes: $P(B_k\mid A)=\frac{P(A\mid B_k)P(B_k)}{P(A)}$

### 🟠 Statistics

$\sigma^2=E[X^2]-\mu^2$ · $Y=aX+b$: $\mu_Y=a\mu+b,\ \sigma_Y=\lvert a\rvert\sigma$ · $\text{Mode}\approx3\,\text{Median}-2\,\text{Mean}$
First $n$ naturals: mean $\frac{n+1}2$, var $\frac{n^2-1}{12}$ · $\sum(x-c)^2$ min at mean; $\sum\lvert x-c\rvert$ min at median

### 🟡 Distributions

| Name | Mean | Variance |
|------|:----:|:--------:|
| Bernoulli $p$ | $p$ | $pq$ |
| Binomial $n,p$ | $np$ | $npq$ |
| Geometric $p$ (trials) | $1/p$ | $q/p^2$ |
| Neg. Binomial $r,p$ | $r/p$ | $rq/p^2$ |
| Hypergeometric | $nK/N$ | $n\frac KN\frac{N-K}N\frac{N-n}{N-1}$ |
| Poisson $\lambda$ | $\lambda$ | $\lambda$ |
| Uniform $a,b$ | $\frac{a+b}2$ | $\frac{(b-a)^2}{12}$ |
| Exponential $\lambda$ | $1/\lambda$ | $1/\lambda^2$ |
| Normal $\mu,\sigma^2$ | $\mu$ | $\sigma^2$ |

### 🟢 Relations

$\operatorname{Var}(X\pm Y)=\operatorname{Var}X+\operatorname{Var}Y\pm2\operatorname{Cov}$ · $\operatorname{Cov}=E[XY]-E[X]E[Y]$ · $\rho=\frac{\operatorname{Cov}}{\sigma_X\sigma_Y}$ · $\rho^2=b_{yx}b_{xy}$
Markov: $P(X\ge a)\le\frac{E[X]}a$ · Chebyshev: $P(\lvert X-\mu\rvert\ge k\sigma)\le\frac1{k^2}$ · CLT: $\bar X\approx N(\mu,\sigma^2/n)$

### 🔵 CSE one-liners

Coupon collector $nH_n$ · Inversions $\frac{n(n-1)}4$ · Fixed points $1$ · Quicksort $\approx2n\ln n$ · Birthday $\approx1.177\sqrt m$ · Slotted ALOHA $\frac1e$ · HH $=6$, HT $=4$

---

## ✅ Mastery checklist

- [ ] Can state and use Bayes' theorem in 4 steps without notes
- [ ] Can list mean and variance of all 9 distributions from memory
- [ ] Know the 10 standard $\Phi(z)$ values
- [ ] Can solve "expected number of …" with indicator variables
- [ ] Can find combined mean/variance and transformation effects instantly
- [ ] Have solved all 20 practice questions without hints
- [ ] Re-read the Trap Vault before every mock

<div align="center">

**⭐ Master the formulas, respect the traps, and convert Probability & Statistics into guaranteed marks. ⭐**

</div>
