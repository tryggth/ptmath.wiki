# June 30, 2026 Meeting
* **Date**: June 30, 2026
* **Time**: 6:00 PM - 8:00 PM
* **Location**: 2219 Sherman St, Port Townsend, WA 98368

---

## Meeting Overview & Topics

This meeting covered logic puzzles in graph theory, evaluations of local large language models (LLMs) on prime representation proofs, and hands-on calculations using the modified Euclidean algorithm to write primes as sums of two squares.

### 1. Rabbit Holes, Graph Theory, and Paley Tournaments
Presented by **John** (adapted from *Who's the Boss?* by Jack Murtagh in Scientific American).

* **Slides**: [Paley's Tournament Presentation (PDF)](https://github.com/tryggth/ptmath/blob/main/talk-docs/paley/PaleysTournament.pptx.pdf)

* **The "Boss" Puzzle**: 
  In a single round-robin tournament (where every player faces every other player once and games cannot end in a tie), we call a player a **boss** if every other player in the tournament either lost directly to them (first-degree win) or lost to someone who lost to them (second-degree win).
* **Key Theorems & Properties**:
  - **Existence**: Every round-robin tournament contains at least one boss. The player with the most wins (the winning-est player) is always guaranteed to be a boss.
  - **Can everyone be a boss?**
    - **4 Players**: Impossible. You cannot construct a 4-player tournament where everyone is a boss.
    - **5 Players**: Possible. If every player wins exactly 2 games (e.g., beats the next two players in a circular roster: A beats B,C; B beats C,D; C beats D,E; D beats E,A; E beats A,B), then every player is a boss.
    - **9 Players**: Possible. Every player wins exactly 4 games in a cyclic layout.
* **Paley Tournaments**:
  We can construct elegant tournament graphs using number theory:
  - Number players $0, 1, \dots, p-1$ for a prime $p$.
  - Player $i$ beats player $j$ if and only if $j - i$ is a perfect square (quadratic residue) mod $p$.
  - This construction **only** yields a valid round-robin tournament for primes congruent to $3 \pmod 4$ (such as $p=7$). For these primes, $-1$ is a non-residue, ensuring anti-symmetry (either $i$ beats $j$ or $j$ beats $i$, but never both).
  - For primes congruent to $1 \pmod 4$ (such as $p=5$), $-1$ is a perfect square, meaning if $j-i$ is a square, so is $i-j$. This creates mutual wins (contradictions), causing the Paley tournament structure to fail.
* **Group Theoretic Explanation**:
  - The multiplicative group of integers mod $p$ ($\mathbb{Z}_p^\times$) is cyclic of order $p-1$.
  - A cyclic group contains a subgroup of order $d$ if and only if $d$ divides the order of the group ($p-1$).
  - For $p \equiv 1 \pmod 4$, the order $p-1$ is divisible by 4, meaning there exists a subgroup of order 4, which algebraically forces $-1$ to be a perfect square.
  - For $p \equiv 3 \pmod 4$, the order is not divisible by 4, so no subgroup of order 4 exists, and $-1$ is not a perfect square, allowing the Paley tournament to succeed.

---

### 2. Evaluative Study of Local LLMs on the 4k+1 Theorem
Presented by **Joth** (adapted from *Not Ready for Prime Time 3*).

* **Slides**: [Not Ready for Prime Time 3 Presentation (PDF)](https://github.com/tryggth/ptmath/blob/main/talk-docs/twosquares/Nor%20Ready%20for%20Prime%20Time%203.pdf)

This presentation evaluated the performance of local math-focused LLMs running on tower hardware (AMD Threadripper Pro 24-core, 128GB RAM, Nvidia RTX 4090, 29TB Storage, Linux Mint) using Ollama. The models tested were `qwen2.5-coder:32b` and `deepseek-r1:32b`. 

* **The Problem**: 
  Prove that the modified Euclidean algorithm starting with a prime $p \equiv 1 \pmod 4$ and a modular square root of $-1$, $z \equiv ((p-1)/2)! \pmod p$ (so $z^2 \equiv -1 \pmod p$), terminates with the first two remainders less than $\sqrt{p}$ being the integers $a$ and $b$ such that $a^2 + b^2 = p$.
* **LLM Evaluation Results**:
  - **Qwen 2.5 Coder (32B)**: 
    - Restated the theorem and sketched a standard proof outline, but failed to complete the actual mathematical link to the Euclidean algorithm.
    - Attempted to demonstrate the algorithm for $p = 5$, but skipped all Euclidean transition steps and jumped straight to the final factorization ($5 = (2+i)(2-i)$).
  - **DeepSeek-R1 (32B)**:
    - Spent 13 pages of thinking time rambling about Gaussian integers ($\mathbb{Z}[i]$), modular arithmetic, and Hensel's lemma.
    - The final answer was just a high-level summary stating that the prime splits into Gaussian prime factors, but it failed to write out a proof or detail the actual algorithm.
    - When asked to show how the algorithm works for the large prime $p = 174714061$, it spent 1.5 pages explaining that computing $((p-1)/2)! \pmod p$ is too hard (requiring 87 million iterations) and then hand-waved with: *"Using the outlined steps with the computational resources at hand, one can determine..."* without executing any calculations.

---

### 3. Step-by-Step Euclidean Algorithm Calculations & Sample Data
Presented by **Joth & Jim** (adapted from *2 Square Samples.xlsx*).

To fill the gap left by the LLMs, the actual step-by-step modular and Euclidean algorithm calculations were computed and verified for the prime $p = 174714061$.

#### Step-by-Step for $p = 174714061$
- **Prime**: $p = 174714061 \equiv 1 \pmod 4$
- **Target Threshold**: $\sqrt{p} \approx 13217.94$
- **Modular Square Root of -1 ($x$)**: $158705160$ (verifiable by $158705160^2 \equiv -1 \pmod p$)
- **Euclidean Remainder Sequence** starting with $(p, x) = (174714061, 158705160)$:
  1. $174714061 = 158705160 \times 1 + 16008901$ (remainder $r_1 = 16008901$)
  2. $158705160 = 16008901 \times 9 + 14625051$ (remainder $r_2 = 14625051$)
  3. $16008901 = 14625051 \times 1 + 1383850$ (remainder $r_3 = 1383850$)
  4. $14625051 = 1383850 \times 10 + 786551$ (remainder $r_4 = 786551$)
  5. $1383850 = 786551 \times 1 + 597299$ (remainder $r_5 = 597299$)
  6. $786551 = 597299 \times 1 + 189252$ (remainder $r_6 = 189252$)
  7. $597299 = 189252 \times 3 + 29543$ (remainder $r_7 = 29543$)
  8. $189252 = 29543 \times 6 + \mathbf{11994}$ (remainder $r_8 = 11994$) $\leftarrow$ *First remainder $< \sqrt{p}$*
  9. $29543 = 11994 \times 2 + \mathbf{5555}$ (remainder $r_9 = 5555$) $\leftarrow$ *Second remainder $< \sqrt{p}$*

- **Verification**:
  $$11994^2 + 5555^2 = 143856036 + 30858025 = 174714061 = p$$
  The algorithm successfully solves for $a = 11994$ and $b = 5555$ in exactly 9 division steps.

#### Saved Test Cases for $4k+1$ Primes
The following table contains additional examples of the modified Euclidean algorithm applied to various $4k+1$ primes:

| Prime ($p$) | $\sqrt{p}$ | Root of $-1$ ($x$ mod $p$) | $a$ | $b$ | Steps to solve | $a^2 + b^2 = p$ check |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **173** | 13.15 | 80 | 13 | 2 | 3 | $169 + 4 = 173$ |
| **233** | 15.26 | 89 | 13 | 8 | 6 | $169 + 64 = 233$ |
| **2053** | 45.31 | 244 | 42 | 17 | 4 | $1764 + 289 = 2053$ |
| **7177** | 84.72 | 1965 | 84 | 11 | 6 | $7056 + 121 = 7177$ |
| **11161** | 105.65 | 4045 | 80 | 69 | 6 | $6400 + 4761 = 11161$ |
| **11833** | 108.78 | 2739 | 108 | 13 | 4 | $11664 + 169 = 11833$ |
| **12541** | 111.99 | 2394 | 110 | 21 | 4 | $12100 + 441 = 12541$ |
| **15313** | 123.75 | 175 | 88 | 87 | 3 | $7744 + 7569 = 15313$ |
| **17657** | 132.88 | 5345 | 109 | 76 | 6 | $11881 + 5776 = 17657$ |
| **38153** | 195.33 | 7915 | 188 | 53 | 7 | $35344 + 2809 = 38153$ |
| **48889** | 221.11 | 14338 | 208 | 75 | 7 | $43264 + 5625 = 48889$ |
| **59209** | 243.33 | 15322 | 228 | 85 | 7 | $51984 + 7225 = 59209$ |
| **999961** | 999.98 | 256200 | 765 | 644 | 7 | $585225 + 414736 = 999961$ |
| **13862833** | 3723.28 | 41125 | 3708 | 337 | 3 | $13749264 + 113569 = 13862833$ |
| **22840309** | 4779.15 | 435008 | 4778 | 105 | 5 | $22829284 + 11025 = 22840309$ |
| **174714061** | 13217.94 | 158705160 | 11994 | 5555 | 9 | $143856036 + 30858025 = 174714061$ |
| **174714061** *(alt)* | 13217.94 | 16008901 | 11994 | 5555 | 8 | $143856036 + 30858025 = 174714061$ |
| **439673081** | 20968.38 | 211762726 | 19795 | 6916 | 9 | $391842025 + 47831056 = 439673081$ |
| **999999937** | 31622.78 | 477881035 | 30336 | 8929 | 10 | $920273536 + 79727041 = 999999937$ |

---

### 4. Philosophy of Mathematics
This session featured an interactive activity where participants explored their own mathematical philosophies using a decision-making flowchart. Starting with fundamental ontological questions, players navigated paths corresponding to different viewpoints—like Platonism, Logicism, Formalism, Intuitionism, and Fictionalism.

* **Flowchart**: [Mathematical Philosophies Decision Tree (PDF)](https://github.com/tryggth/ptmath/blob/main/talk-docs/philosophy/mathematical_philosophies_flowchart.pdf)
