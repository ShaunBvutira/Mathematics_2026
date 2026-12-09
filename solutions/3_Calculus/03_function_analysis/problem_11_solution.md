### Problem 11. A Parameter and the Number of Extrema

#### Question

For

$$f_a(x) = x^3 - 3ax$$

depending on $a \in \mathbb{R}$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

---

### Solution

#### Step 1. Compute the First and Second Derivatives

Since $f_a(x) = x^3 - 3ax$ is a polynomial, it is defined and infinitely differentiable everywhere on $\mathbb{R}$.

1. **First derivative:**
   $$f_a'(x) = 3x^2 - 3a = 3(x^2 - a)$$

2. **Second derivative:**
   $$f_a''(x) = 6x$$

A point $x_0 \in \mathbb{R}$ is a **critical point** of $f_a$ if $f_a'(x_0) = 0$:

$$3(x^2 - a) = 0 \iff x^2 = a$$

The number of real solutions to $x^2 = a$ depends entirely on the sign of the parameter $a$: $a < 0$, $a = 0$, or $a > 0$.

---

#### Step 2. Separate and Analyze the Three Parameter Cases

##### Case 1: $a < 0$ (No Critical Points — Strictly Increasing Function)

1. **Number of critical points:**
   Because $x^2 \ge 0$ for all $x \in \mathbb{R}$ while $a < 0$, the equation $x^2 = a$ has **no real solutions**. Hence, $f_a$ has **$0$ critical points**.

2. **Monotonicity and character:**
   For every $x \in \mathbb{R}$, since $-a > 0$:
   $$f_a'(x) = 3(x^2 - a) = 3(x^2 + \vert{}a\vert{}) \ge 3\vert{}a\vert{} > 0$$
   Because $f_a'(x) > 0$ everywhere on $\mathbb{R}$, $f_a$ is **strictly increasing** on $(-\infty, \infty)$ and has **no local extrema** (no local maxima or minima). Its minimum slope occurs at the inflection point $x = 0$, where $f_a'(0) = -3a > 0$.

---

##### Case 2: $a = 0$ (One Critical Point — Horizontal Inflection Point, No Extremum)

When $a = 0$, the function simplifies to $f_0(x) = x^3$, with derivatives $f_0'(x) = 3x^2$ and $f_0''(x) = 6x$.

1. **Number of critical points:**
   Solving $3x^2 = 0$ yields a single repeated root $x = 0$. Hence, $f_0$ has **$1$ critical point** at $(0, 0)$.

2. **Character of the critical point $x = 0$:**
   - **First Derivative Test:** For $x < 0$, $f_0'(x) = 3x^2 > 0$; for $x > 0$, $f_0'(x) = 3x^2 > 0$. Since $f_0'(x)$ does **not** change sign across $x = 0$, $f_0$ remains strictly increasing on all of $\mathbb{R}$.
   - **Second Derivative / Concavity:** $f_0''(0) = 0$, while $f_0''(x) = 6x < 0$ for $x < 0$ (concave down) and $f_0''(x) > 0$ for $x > 0$ (concave up).
   - **Conclusion:** $x = 0$ is a **stationary inflection point** (horizontal tangent line $y = 0$, crossing from concave down to concave up) and **not a local extremum**.

---

##### Case 3: $a > 0$ (Two Critical Points — One Local Maximum and One Local Minimum)

1. **Number of critical points:**
   For $a > 0$, solving $x^2 = a$ yields **two distinct real critical points**:
   $$x_1 = -\sqrt{a} \qquad \text{and} \qquad x_2 = \sqrt{a}$$

2. **Character of each critical point (via First and Second Derivative Tests):**
   - **At $x_1 = -\sqrt{a}$:**
     - Second derivative: $f_a''(-\sqrt{a}) = 6(-\sqrt{a}) = -6\sqrt{a} < 0$.
     - First derivative sign: $f_a'(x) = 3(x + \sqrt{a})(x - \sqrt{a})$ changes from **positive** (on $(-\infty, -\sqrt{a})$) to **negative** (on $(-\sqrt{a}, \sqrt{a})$).
     - **Conclusion:** $x_1 = -\sqrt{a}$ is a **strict local maximum**, with local maximum value:
       $$f_a(-\sqrt{a}) = (-\sqrt{a})^3 - 3a(-\sqrt{a}) = -a\sqrt{a} + 3a\sqrt{a} = 2a\sqrt{a} = 2a^{3/2}$$
   - **At $x_2 = \sqrt{a}$:**
     - Second derivative: $f_a''(\sqrt{a}) = 6(\sqrt{a}) = 6\sqrt{a} > 0$.
     - First derivative sign: $f_a'(x)$ changes from **negative** (on $(-\sqrt{a}, \sqrt{a})$) to **positive** (on $(\sqrt{a}, \infty)$).
     - **Conclusion:** $x_2 = \sqrt{a}$ is a **strict local minimum**, with local minimum value:
       $$f_a(\sqrt{a}) = (\sqrt{a})^3 - 3a(\sqrt{a}) = a\sqrt{a} - 3a\sqrt{a} = -2a\sqrt{a} = -2a^{3/2}$$

---

#### Step 3. Summary Table Across All Parameter Cases

| Parameter Case | Number of Critical Points | Critical Point(s) | Sign of $f_a'(x)$ | Character of Critical Point(s) | Overall Graph Shape |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$a < 0$** | **$0$** | None | $f_a'(x) > 0$ on $\mathbb{R}$ | No extrema | Strictly increasing cubic with positive slope everywhere ($f_a'(0) = -3a > 0$) |
| **$a = 0$** | **$1$** | $x = 0$ | $f_0'(x) > 0$ for $x \neq 0$, $f_0'(0) = 0$ | **Horizontal inflection point** at $(0, 0)$ (no extremum) | Strictly increasing cubic flattening horizontally at the origin |
| **$a > 0$** | **$2$** | $x = -\sqrt{a}$ and $x = \sqrt{a}$ | $+$ on $(-\infty, -\sqrt{a})$, $-$ on $(-\sqrt{a}, \sqrt{a})$, $+$ on $(\sqrt{a}, \infty)$ | **Local max** at $(-\sqrt{a}, 2a^{3/2})$; **local min** at $(\sqrt{a}, -2a^{3/2})$ | Classic S-shaped cubic wave with a peak and a valley |

---

#### Step 4. Justify Why the Structure of the Graph Changes

1. **Superposition of Two Competing Terms ($x^3$ vs. $-3ax$):**
   The function $f_a(x) = x^3 - 3ax$ combines a cubic term $x^3$ (whose slope $3x^2 \ge 0$ always pushes the graph upward) with a linear term $-3ax$ (which adds a constant vertical tilt of slope $-3a$ everywhere):
   - When **$a < 0$**, $-3a > 0$, so the linear term tilts the cubic **upward**. Both $3x^2$ and $-3a$ contribute positive slopes, eliminating any flat spots and making the curve climb monotonically.
   - At the threshold **$a = 0$**, the upward tilt vanishes ($-3a = 0$), allowing the slope at the origin to drop to $f_0'(0) = 0$—creating a single **degenerate (double) root** of $f_0'(x) = 3x^2 = 0$.
   - When **$a > 0$**, $-3a < 0$, so the linear term tilts the cubic **downward** near the origin ($f_a'(0) = -3a < 0$). Because $3x^2$ still dominates for large $\vert{}x\vert{}$ (where $3x^2 > 3a$), the curve must rise for $x < -\sqrt{a}$, dip downward across the interval $(-\sqrt{a}, \sqrt{a})$, and rise again for $x > \sqrt{a}$.

2. **Geometric Shift of the Derivative Parabola:**
   Graphically, $f_a'(x) = 3x^2 - 3a$ is an upward-opening parabola shifted vertically by $-3a$:
   - For $a < 0$, its vertex $(0, -3a)$ lies **above** the $x$-axis ($0$ roots).
   - For $a = 0$, its vertex $(0, 0)$ sits **tangent** to the $x$-axis ($1$ double root, no sign change).
   - For $a > 0$, its vertex $(0, -3a)$ drops **below** the $x$-axis, slicing through the $x$-axis at two symmetric points $\pm\sqrt{a}$ where $f_a'$ changes sign (a **pitchfork bifurcation** of critical points).

```text
    Case 1: a < 0                   Case 2: a = 0                   Case 3: a > 0
  (0 critical points)             (1 critical point)              (2 critical points)

          y                               y                               y
          ^      /                        ^      /                        ^        /
          |     /                         |     /                     .--.|       /
          |    /                          |    /                    .'   ||      /
  --------+---/---------> x       --------+--*----------> x       -/-----++-----/---> x
          |  / (slope -3a > 0)            | / (inflection at 0)   /      ||    /
          | /                             |/                     /       |'--'
          |/                             /|                     /    -sqrt(a) sqrt(a)
