<div align="center">

# `%` &nbsp;PERCENTAGES — THE NO-PEN PLAYBOOK

![GATE](https://img.shields.io/badge/GATE-Aptitude_%26_DI-00C853?style=for-the-badge&labelColor=0d1117)
![Topic](https://img.shields.io/badge/TOPIC-Percentages-2979FF?style=for-the-badge&labelColor=0d1117)
![Target](https://img.shields.io/badge/TARGET-%3C15s_per_question-FF9100?style=for-the-badge&labelColor=0d1117)
![Mode](https://img.shields.io/badge/MODE-No_Pen_Mental_Math-FF1744?style=for-the-badge&labelColor=0d1117)

**Percentages are not arithmetic. They are scaling operators.**

</div>

Pen-and-paper multiplication ($\frac{x}{100} \times y$) is an $O(n^2)$ brute-force trap that burns clock cycles in GATE General Aptitude and Data Interpretation. Treat percentages as **fraction opcodes**, **decimal bit-shifts** and **ratio pipelines** and you solve ~95% of percentage questions mentally in under 15 seconds.

---

## 🎨 Color Legend

| Color | Meaning |
|:--:|:--|
| 🟩 | Result / final answer |
| 🟦 | Law / formula / rule |
| 🟨 | Tip / shortcut |
| 🟥 | Trap / mistake |
| 🟪 | GATE CSE crossover |

## 🧭 Index

[![L0](https://img.shields.io/badge/L0-No--Pen_CPU-00C853?style=flat-square)](#level-0)
[![L1](https://img.shields.io/badge/L1-Fraction_Vault-2979FF?style=flat-square)](#level-1)
[![L2](https://img.shields.io/badge/L2-Anchor_%26_AB_Law-00B8D4?style=flat-square)](#level-2)
[![L3](https://img.shields.io/badge/L3-Successive_Changes-FFC400?style=flat-square)](#level-3)
[![L4](https://img.shields.io/badge/L4-DI_Approximation-FF9100?style=flat-square)](#level-4)
[![L5](https://img.shields.io/badge/L5-6_Archetypes-D500F9?style=flat-square)](#level-5)
[![L6](https://img.shields.io/badge/L6-7_Deadly_Traps-FF1744?style=flat-square)](#level-6)
[![L7](https://img.shields.io/badge/L7-Visualizer-7C4DFF?style=flat-square)](#level-7)

---

<a id="level-0"></a>
## 🟩 Level 0 — The "No-Pen" CPU Architecture

![](https://img.shields.io/badge/4_MENTAL_LAWS-00C853?style=flat-square&labelColor=0d1117)

Install these four hardware-level operations before touching a single formula.

### 1️⃣ The Commutative Mirror — $x\%$ of $y$ = $y\%$ of $x$

Percent means $\times \frac{1}{100}$ and multiplication commutes. Move the `%` to whichever number gives the cleaner fraction.

| Brute force | Mirror | Result |
|:--|:--|:--:|
| $16\%$ of $25$ | $25\%$ of $16 = \frac{1}{4} \times 16$ | $\color{#00C853}{\mathbf{4}}$ |
| $64\%$ of $12.5$ | $12.5\%$ of $64 = \frac{1}{8} \times 64$ | $\color{#00C853}{\mathbf{8}}$ |
| $72\%$ of $16.\overline{6}$ | $16.\overline{6}\%$ of $72 = \frac{1}{6} \times 72$ | $\color{#00C853}{\mathbf{12}}$ |

### 2️⃣ The Decimal-Shift Registers — $100\%,\ 10\%,\ 1\%,\ 0.1\%$

Every number holds four instant registers: slide the decimal point left. Decompose any ugly percentage into sums or differences of them.

| Query | Decomposition | Result |
|:--|:--|:--:|
| $43\%$ of $600$ | $(50\% - 10\% + 3\%) = 300 - 60 + 18$ | $\color{#00C853}{\mathbf{258}}$ |
| $98.5\%$ of $400$ | $(100\% - 1\% - 0.5\%) = 400 - 4 - 2$ | $\color{#00C853}{\mathbf{394}}$ |
| $19\%$ of $350$ | $(20\% - 1\%) = 70 - 3.5$ | $\color{#00C853}{\mathbf{66.5}}$ |

### 3️⃣ The Halving-Doubling Balancer — $x\%$ of $y = 2x\%$ of $\frac{y}{2}$

Kill `.5` decimals: double the percentage, halve the base (repeat as needed).

| Query | Balance | Result |
|:--|:--|:--:|
| $3.5\%$ of $800$ | $7\%$ of $400$ | $\color{#00C853}{\mathbf{28}}$ |
| $17.5\%$ of $40$ | $35\%$ of $20 \to 70\%$ of $10$ | $\color{#00C853}{\mathbf{7}}$ |
| $45\%$ of $220$ | $90\%$ of $110$ | $\color{#00C853}{\mathbf{99}}$ |

### 4️⃣ The Scaling Multiplier Mindset — *Never add, always multiply*

```diff
- +20%  is NOT "+20"       ❌ additive offset
+ +20%  =  ×1.2  (×6/5)    ✅ multiplicative operator

- -15%  is NOT "-15"       ❌
+ -15%  =  ×0.85 (×17/20)  ✅

+ +100% =  ×2   (doubles)
+ +200% =  ×3   (triples)
+ +x%   =  ×(1 + x/100)
```

---

<a id="level-1"></a>
## 🟦 Level 1 — The Fraction Opcode Vault

![](https://img.shields.io/badge/6_GENEALOGICAL_FAMILIES-2979FF?style=flat-square&labelColor=0d1117)

> [!TIP]
> Never memorize a flat 1-to-20 table; isolated facts drop under exam pressure. Memorize **6 root families** and derive any member with a 1-second bit-shift ($\div 2$ or $\times k$).

| Family | Root Opcode | Bit-Shift Chain (exact values) | High-Yield Multiples |
|:--|:--|:--|:--|
| 🟦 **1. Binary** ($\div 2$) | $\frac{1}{2}=50\%$ | $\frac{1}{4}=25\% \to \frac{1}{8}=12.5\% \to \frac{1}{16}=6.25\%$ | $\frac{3}{8}=37.5\%$, $\frac{5}{8}=62.5\%$, $\frac{7}{8}=87.5\%$ |
| 🟩 **2. Ternary** ($\div 3$) | $\frac{1}{3}=33.\overline{3}\%$ | $\frac{1}{6}=16.\overline{6}\% \to \frac{1}{12}=8.\overline{3}\% \to \frac{1}{24}=4.1\overline{6}\%$ | $\frac{2}{3}=66.\overline{6}\%$, $\frac{5}{6}=83.\overline{3}\%$, $\frac{7}{12}=58.\overline{3}\%$ |
| 🟨 **3. Decimal** ($\div 5$) | $\frac{1}{5}=20\%$ | $\frac{1}{10}=10\% \to \frac{1}{20}=5\% \to \frac{1}{25}=4\% \to \frac{1}{40}=2.5\%$ | $\frac{3}{5}=60\%$, $\frac{4}{5}=80\%$, $\frac{3}{20}=15\%$ |
| 🟧 **4. Twin Mirrors** (9 & 11) | $\frac{1}{9}=11.\overline{1}\%$ & $\frac{1}{11}=9.\overline{09}\%$ | $\frac{k}{9} = kk.kk\ldots\%$ and $\frac{k}{11} = (9k).(9k)\ldots\%$ | $\frac{4}{9}=44.\overline{4}\%$, $\frac{7}{9}=77.\overline{7}\%$, $\frac{4}{11}=36.\overline{36}\%$, $\frac{8}{11}=72.\overline{72}\%$ |
| 🟪 **5. Cyclic 7** | $\frac{1}{7}=14.28\%$ | Multiply $14 \times k$; digits cycle `142857`. $\frac{1}{14}=7.14\%$ | $\frac{2}{7}=28.57\%$, $\frac{3}{7}=42.85\%$, $\frac{4}{7}=57.14\%$, $\frac{5}{7}=71.42\%$ |
| 🟥 **6. GATE Snipers** | Primes & hybrids | $\frac{1}{13}=7.69\%$, $\frac{1}{15}=6.6\%$, $\frac{1}{17}=5.88\%$, $\frac{1}{18}=5.5\%$, $\frac{1}{19}=5.26\%$ | $\frac{2}{15}=13.3\%$, $\frac{4}{15}=26.6\%$, $\frac{1}{30}=3.3\%$ |

### Decoding "Ugly" Percentages Without a Pen

Split at $50\%$ or $100\%$:

| Ugly | Split | Fraction |
|:--|:--|:--:|
| $58.\overline{3}\%$ | $50\% + 8.\overline{3}\% = \frac{1}{2} + \frac{1}{12}$ | $\color{#00C853}{\mathbf{\frac{7}{12}}}$ |
| $43.75\%$ | $50\% - 6.25\% = \frac{1}{2} - \frac{1}{16}$ | $\color{#00C853}{\mathbf{\frac{7}{16}}}$ |
| $56.25\%$ | $50\% + 6.25\% = \frac{1}{2} + \frac{1}{16}$ | $\color{#00C853}{\mathbf{\frac{9}{16}}}$ |
| $116.\overline{6}\%$ | $100\% + 16.\overline{6}\% = 1 + \frac{1}{6}$ | $\color{#00C853}{\mathbf{\frac{7}{6}}}$ |
| $137.5\%$ | $100\% + 37.5\% = 1 + \frac{3}{8}$ | $\color{#00C853}{\mathbf{\frac{11}{8}}}$ |

---

<a id="level-2"></a>
## 🟦 Level 2 — The Base Anchor & The AB Constant-Product Law

![](https://img.shields.io/badge/ZERO--EQUATION_ENGINE-00B8D4?style=flat-square&labelColor=0d1117)

### 1. The Denominator Anchor Rule

> [!IMPORTANT]
> Whichever quantity follows **"of"** or **"than"** ALWAYS goes in the denominator.

| Question | Formula |
|:--|:--|
| "A is what % of B?" | $\color{#2979FF}{\frac{A}{B} \times 100}$ |
| "A is what % more than B?" | $\color{#2979FF}{\frac{A - B}{B} \times 100}$ |
| "B is what % less than A?" | $\color{#2979FF}{\frac{A - B}{A} \times 100}$ |

> [!WARNING]
> **Percentage points vs. percentage change** (classic GATE DI trap). Accuracy rising from $80\%$ to $88\%$ is **+8 percentage points**, NOT $+8\%$. Relative change: $\frac{88-80}{80} \times 100 = \color{#00C853}{\mathbf{+10\%}}$.

### 2. The AB Constant-Product Law

Whenever $A \times B = K$ (Price × Consumption = Budget, Speed × Time = Distance, Length × Breadth = Area, Clock Frequency × Execution Time = Cycles):

$$\color{#2979FF}{A \uparrow \tfrac{n}{d} \implies B \downarrow \tfrac{n}{d+n}} \qquad\qquad \color{#2979FF}{A \downarrow \tfrac{n}{d} \implies B \uparrow \tfrac{n}{d-n}}$$

> [!TIP]
> Why it works: $A$ up by $\frac{1}{4}$ means ratio $4 \to 5$. To keep the product fixed, $B$ must go $5 \to 4$, a drop of $\frac{1}{5} = 20\%$.

**GATE CSE 2-second solves** 🟪

| Scenario | Mental step | Answer |
|:--|:--|:--:|
| **CPU pipeline:** clock drops $20\%$ ($-\frac{1}{5}$). IPC needed for same time? | $+\frac{1}{5-1}$ | $\color{#00C853}{\mathbf{+25\%}}$ |
| **Fuel budget:** petrol up $33.\overline{3}\%$ ($+\frac{1}{3}$). Consumption change? | $-\frac{1}{3+1}$ | $\color{#00C853}{\mathbf{-25\%}}$ |
| **Height reversal:** A is $25\%$ ($+\frac{1}{4}$) taller than B. B is shorter by? | $-\frac{1}{4+1}$ | $\color{#00C853}{\mathbf{20\%}}$ |

---

<a id="level-3"></a>
## 🟨 Level 3 — Successive Changes & Dimensional Scaling

![](https://img.shields.io/badge/PICK_THE_FASTEST_TOOL-FFC400?style=flat-square&labelColor=0d1117)

### 🔧 Tool A — The Net Formula *(clean integers)*

$$\color{#2979FF}{\text{Net}\% = a + b + \frac{ab}{100}}$$

* **Commutativity Law:** order NEVER matters. $+30\%$ then $-20\%$ = $-20\%$ then $+30\%$ = $+4\%$.
* **Symmetry Loss Law:** $+x\%$ then $-x\%$ ALWAYS loses: $\color{#FF1744}{-\frac{x^2}{100}\%}$

```diff
+ Example:  +20% then -20%  ⟹  -(20²)/100  =  -4%
```

### 🔧 Tool B — The Ratio Pipeline *(fractions & 3+ steps)*

Write each step as `Initial → Final` and cancel diagonally before multiplying.

**Mental trace:** dataset shrinks $20\%$ (dedup), grows $37.5\%$ (new batch), shrinks $9.09\%$ (filter).

```text
 -20%    = -1/5   :   5  →  4
+37.5%   = +3/8   :   8  → 11
 -9.09%  = -1/11  :  11  → 10

 4/5 × 11/8 × 10/11   →  cancel 11/11, 4 into 8, 10 into 5
 ──────────────────────────────────────────────
 Result :  1 → 1   ⟹   0% net change   (no calculator)
```

### 🔧 Tool C — 2D / 3D Geometry Scaling *(GATE favorite)*

Every linear dimension scales by $k = 1 + \frac{x}{100}$:

| Dimension | Quantity | Multiplier |
|:--:|:--|:--:|
| 🟦 1D | Perimeter, circumference, diagonal | $k^1$ |
| 🟩 2D | Area, surface area | $k^2$ |
| 🟪 3D | Volume, mass at constant density | $k^3$ |

**Example:** sphere radius $+10\%$ ($k = 1.1$): Surface Area $1.1^2 = 1.21 \Rightarrow \color{#00C853}{\mathbf{+21\%}}$, Volume $1.1^3 = 1.331 \Rightarrow \color{#00C853}{\mathbf{+33.1\%}}$.

> [!TIP]
> **Small-change calculus hack** ($\lvert x \rvert \le 5\%$): Area $\approx 2x\%$ (exact $2x + \frac{x^2}{100}$), Volume $\approx 3x\%$. Example: $+2\%$ radius gives volume $\approx +6\%$ (exact $+6.1208\%$).

---

<a id="level-4"></a>
## 🟧 Level 4 — No-Pen Division & GATE DI Approximation Hacks

![](https://img.shields.io/badge/DON'T_FIGHT_THE_VIRTUAL_CALCULATOR-FF9100?style=flat-square&labelColor=0d1117)

### 1. Denominator-Shift Hack *(anchor to a round base)*

Evaluate $\frac{347}{812}$:

1. Shift denominator $812 \to 800$ (subtract $12 = 1.5\%$ of $800$).
2. Shift numerator by the same percentage: $-1.5\%$ of $347 \approx -5.2$.

$$\frac{347}{812} \approx \frac{341.8}{800} = \frac{341.8}{8}\% \approx \color{#00C853}{\mathbf{42.73\%}} \quad (\text{exact } 42.734\%)$$

### 2. Anchor-Fraction Bracketing

Evaluate $\frac{59}{143}$:

1. $10\%$ of $143 = 14.3 \Rightarrow 40\% = 57.2$
2. Remainder $= 59 - 57.2 = 1.8$
3. $1\% = 1.43$, so $1.8 \approx 1.25\%$
4. Answer: $40\% + 1.25\% = \color{#00C853}{\mathbf{41.25\%}}$ (exact $41.259\%$)

### 3. Zero-Cross-Multiplication Comparison

Compare $\frac{41}{78}$ vs. $\frac{49}{91}$:

* Numerator growth: $41 \to 49$ = $+8$ on $41 \approx +19.5\%$
* Denominator growth: $78 \to 91$ = $+13$ on $78 = +\frac{1}{6} = +16.\overline{6}\%$
* Numerator grew faster ⟹ $\color{#00C853}{\mathbf{\frac{49}{91}}}$ is strictly larger.

---

<a id="level-5"></a>
## 🟪 Level 5 — The 6 Classic GATE Archetypes

![](https://img.shields.io/badge/NO--PEN_TEMPLATES-D500F9?style=flat-square&labelColor=0d1117)

### 1. Venn Diagrams — overlap in 3 seconds

$$\color{#2979FF}{n(A \cup B) = n(A) + n(B) - n(A \cap B) = 100\% - \text{Neither}}$$

> **Shortcut:** add the two sets. Whatever spills past $(100\% - \text{Neither})$ is the exact overlap.

**Example:** $70\%$ passed OS, $65\%$ passed DBMS, $15\%$ failed both. At least one $= 85\%$. Sum $= 135\%$. Both $= 135 - 85 = \color{#00C853}{\mathbf{50\%}}$.

### 2. "Of Total" vs. "Of the Remaining" — the chained-spend trap

```diff
+ Independent : "20% on rent and 30% on food"            ⟹ Left = 100 - (20+30) = 50%
+ Sequential  : "20% on rent, 30% of the REMAINING food"  ⟹ Left = 0.8 × 0.7    = 56%
```

> [!IMPORTANT]
> Always chain the retained fractions directly to the final balance.

### 3. Mixtures — the "Constant Component" anchor (Potato Paradox)

Never set up quadratics for evaporation or dilution. Track ONLY the component whose absolute mass does not change (pulp in fruit, salt in brine).

**Example:** $20$ kg watermelon is $90\%$ water ($10\%$ pulp $= 2$ kg). After drying it is $80\%$ water ($20\%$ pulp).

* The $2$ kg of pulp never evaporated. Now $2$ kg $= 20\% = \frac{1}{5}$ of the new weight.
* New weight $= 2 \times 5 = \color{#00C853}{\mathbf{10\ kg}}$. Going from $90\%$ to $80\%$ water **halves** the weight.

### 4. Exam Passing-Mark Number Line

**Example:** A scores $30\%$ and fails by $15$. B scores $42\%$ and passes by $9$.

* Percentage gap $= 42 - 30 = 12\%$. Marks gap $= 15 + 9 = 24$.
* $12\% = 24 \Rightarrow 1\% = 2 \Rightarrow$ Max Marks $= \color{#00C853}{\mathbf{200}}$.
* Passing marks $= 30\%(200) + 15 = \color{#00C853}{\mathbf{75}}$ ($37.5\%$).

### 5. Elections — valid vs. total polled

Lock onto what the winner's share is measured against.

| Case | Loser | Margin |
|:--|:--:|:--:|
| Winner gets $60\%$ of **valid** votes | $40\%$ of valid | $20\%$ of valid |
| Winner gets $60\%$ of **total**, $10\%$ invalid | $100 - 60 - 10 = 30\%$ | $30\%$ of total |

### 6. GATE CSE Domain Crossovers 🟪

* **Runtime reduction vs. speedup:** cut runtime $20\%$ ($-\frac{1}{5}$) ⟹ speedup $+\frac{1}{5-1} = +25\%$ ($1.25\times$). Cut $50\%$ ⟹ speedup $+100\%$ ($2\times$).
* **Amdahl's mental limit:** $p = 60\%$ parallelizable leaves $40\%$ serial ⟹ max speedup $\frac{1}{0.4} = \color{#00C853}{\mathbf{2.5\times}}$.
* **Worst-case error propagation:** for $Z = \frac{A^p B^q}{C^r}$, errors add:

$$\color{#2979FF}{\%\Delta Z \approx p(\%\Delta A) + q(\%\Delta B) + r(\%\Delta C)}$$

> Example: $K = \frac{1}{2}mv^2$ with $\pm 2\%$ in $m$ and $\pm 3\%$ in $v$: max error $= 1(2) + 2(3) = \color{#00C853}{\mathbf{8\%}}$.

---

<a id="level-6"></a>
## 🟥 Level 6 — The 7 Deadly GATE Percentage Traps

![](https://img.shields.io/badge/DANGER_ZONE-FF1744?style=flat-square&labelColor=0d1117)

> [!CAUTION]
> Every one of these has cost real marks. Read them before every mock.

| # | Trap | Reality |
|:--:|:--|:--|
| 1 | **"Increased BY 200%" vs. "TO 200%"** | BY $200\%$: $x + 2x = \mathbf{3x}$. TO $200\%$: $\mathbf{2x}$. |
| 2 | **Averaging percentages on unequal bases** (Simpson's paradox) | Batch A $50\%$, Batch B $70\%$ does NOT give $60\%$ unless $\lvert A \rvert = \lvert B \rvert$. |
| 3 | **Successive discount illusion** | $30\% + 20\%$ off is NOT $50\%$. It is $30 + 20 - \frac{600}{100} = \mathbf{44\%}$ off. |
| 4 | **Symmetric reversal fallacy** | $+25\%$ then $-25\%$ loses $\frac{25^2}{100} = \mathbf{6.25\%}$. |
| 5 | **Base swap** | Profit % is on **Cost Price**. Discount % is on **Marked Price**. Growth % is on the **earlier year**. |
| 6 | **NAT rounding decay** | Using $16.7\%$ instead of $\frac{1}{6}$ can push the answer outside tolerance. Keep exact fractions until the last line. |
| 7 | **Ratio-to-percentage shift** | A:B = $3:5$ ⟹ A is $\frac{2}{5} = 40\%$ **less** than B, but B is $\frac{2}{3} = 66.\overline{6}\%$ **more** than A. |

---

<a id="level-7"></a>
## 🟦 Level 7 — Scaling, AB-Rule & Trap Visualizer

![](https://img.shields.io/badge/STATIC_VISUALIZER-7C4DFF?style=flat-square&labelColor=0d1117)

### A. Multiplicative scaling vs. the naive additive trap

```diff
- NAIVE (additive)         :  +x% then -x%  =  0%
+ TRUE  (multiplicative)   :  (1+x)(1-x)    =  1 - x²   ⟹  net  -x²/100 %
```

| $x$ | Naive | True net | Value left from 100 |
|:--:|:--:|:--:|:--:|
| $10\%$ | $0\%$ | $\color{#FF1744}{-1\%}$ | $99$ |
| $20\%$ | $0\%$ | $\color{#FF1744}{-4\%}$ | $96$ |
| $25\%$ | $0\%$ | $\color{#FF1744}{-6.25\%}$ | $93.75$ |
| $30\%$ | $0\%$ | $\color{#FF1744}{-9\%}$ | $91$ |
| $50\%$ | $0\%$ | $\color{#FF1744}{-25\%}$ | $75$ |

### B. AB-Rule reversal: what restores the product?

| $A$ changes by | Fraction | $B$ must change by |
|:--:|:--:|:--:|
| $+10\%$ | $+\frac{1}{10}$ | $\color{#00B8D4}{-9.09\%}$ ($-\frac{1}{11}$) |
| $+20\%$ | $+\frac{1}{5}$ | $\color{#00B8D4}{-16.67\%}$ ($-\frac{1}{6}$) |
| $+25\%$ | $+\frac{1}{4}$ | $\color{#00B8D4}{-20\%}$ ($-\frac{1}{5}$) |
| $+50\%$ | $+\frac{1}{2}$ | $\color{#00B8D4}{-33.\overline{3}\%}$ ($-\frac{1}{3}$) |
| $+100\%$ | $+1$ | $\color{#00B8D4}{-50\%}$ ($-\frac{1}{2}$) |
| $-20\%$ | $-\frac{1}{5}$ | $\color{#00C853}{+25\%}$ ($+\frac{1}{4}$) |
| $-25\%$ | $-\frac{1}{4}$ | $\color{#00C853}{+33.\overline{3}\%}$ ($+\frac{1}{3}$) |
| $-50\%$ | $-\frac{1}{2}$ | $\color{#00C853}{+100\%}$ ($+1$) |

### C. 1D → 2D → 3D geometric explosion

| Linear scale $k$ | 1D ($k$) | 2D ($k^2$) | 3D ($k^3$) |
|:--:|:--:|:--:|:--:|
| $1.05$ | $+5\%$ | $+10.25\%$ | $+15.76\%$ |
| $1.10$ | $+10\%$ | $+21\%$ | $+33.1\%$ |
| $1.20$ | $+20\%$ | $+44\%$ | $+72.8\%$ |
| $1.50$ | $+50\%$ | $+125\%$ | $+237.5\%$ |
| $2.00$ | $+100\%$ | $+300\%$ | $+700\%$ |

`k = 1.5` &nbsp;(1 block ≈ 10%)

```text
1D  █████                          +50%
2D  ████████████▌                  +125%
3D  ███████████████████████▊       +237.5%
```

---

<div align="center">

![](https://img.shields.io/badge/ONE_RULE-NEVER_ADD,_ALWAYS_MULTIPLY-00C853?style=for-the-badge&labelColor=0d1117)

</div>
