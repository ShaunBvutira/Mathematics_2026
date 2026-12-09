### Problem 15. Find the Error in the Monotonicity Analysis

#### Question

For the function

$$
f(x) = x^3 - 3x
$$

the derivative was correctly computed as

$$
f'(x) = 3(x - 1)(x + 1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty, -1) \cup (1, \infty)$, increasing on $(-1, 1)$, has a local minimum at $x = -1$, and a local maximum at $x = 1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

---

### Solution

#### Step 1. Explain Why Identifying Zeros Is Not Enough and Find the Student's Error

1. **Why finding the zeros of $f'(x)$ alone does not determine its sign:**
   Finding the roots $x = -1$ and $x = 1$ of a continuous derivative $f'(x)$ only partitions the real line into open intervals—$(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$—on each of which $f'(x)$ keeps a constant sign (by the Intermediate Value Theorem). Knowing **where** the zeros lie tells you nothing about **whether $f'(x)$ is positive or negative** on each subinterval:
   - Two polynomials with the exact same zeros $-1$ and $1$ can have completely opposite signs—for example, $3(x - 1)(x + 1)$ opens **upward** (positive outside the roots, negative between them), whereas $-3(x - 1)(x + 1)$ opens **downward** (negative outside the roots, positive between them).
   - Moreover, if a zero had even multiplicity—such as $(x - 1)^2$—the derivative would not even change sign across that root.

2. **The specific error in the student's reasoning:**
   The student **inverted the sign pattern of an upward-opening quadratic**:
   - In $f'(x) = 3(x - 1)(x + 1) = 3x^2 - 3$, the leading coefficient is **$a = +3 > 0$**, so the parabola $y = f'(x)$ opens **upward**.
   - An upward-opening parabola sits **above** the $x$-axis ($f'(x) > 0$) **outside** its zeros ($(-\infty, -1)$ and $(1, \infty)$) and dips **below** the $x$-axis ($f'(x) < 0$) **between** its zeros ($(-1, 1)$).
   - The student treated $f'(x)$ as if its leading coefficient were negative (positive between the roots, negative outside), which reversed every monotonicity interval and swapped the local maximum and local minimum.

---

#### Step 2. Construct the Correct Sign Chart for $f'(x) = 3(x - 1)(x + 1)$

Analyze the sign of each factor across the three intervals separated by $x = -1$ and $x = 1$:

| Interval | Sign of $3$ | Sign of $(x + 1)$ | Sign of $(x - 1)$ | Sign of $f'(x) = 3(x - 1)(x + 1)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **$(-\infty, -1)$** | $+$ | $-$ | $-$ | **$(+)(-)(-) = +$** | **Strictly increasing** ($\nearrow$) |
| **$x = -1$** | $+$ | $0$ | $-$ | **$0$** | **Local maximum** |
| **$(-1, 1)$** | $+$ | $+$ | $-$ | **$(+)(+)(-) = -$** | **Strictly decreasing** ($\searrow$) |
| **$x = 1$** | $+$ | $+$ | $0$ | **$0$** | **Local minimum** |
| **$(1, \infty)$** | $+$ | $+$ | $+$ | **$(+)(+)(+) = +$** | **Strictly increasing** ($\nearrow$) |

---

#### Step 3. Correct Intervals of Monotonicity and Character of Extrema

1. **Intervals of monotonicity:**
   - $f(x)$ is **strictly increasing** on $(-\infty, -1]$ and on $[1, \infty)$. *(Note: Do not write $(-\infty, -1) \cup (1, \infty)$ as a single increasing interval, because $f(-2) = -2 < f(2) = 2$ happens to hold here, whereas in general monotonicity holds on each connected interval separately.)*
   - $f(x)$ is **strictly decreasing** on $[-1, 1]$.

2. **Character and values of the local extrema (by the First Derivative Test):**
   - **Local maximum at $x = -1$:** Because $f'(x)$ changes from **positive** on $(-\infty, -1)$ to **negative** on $(-1, 1)$, $f$ has a **local maximum** at $x = -1$, with value:
     $$
     f(-1) = (-1)^3 - 3(-1) = -1 + 3 = 2 \implies \text{local maximum at } (-1, 2).
     $$
   - **Local minimum at $x = 1$:** Because $f'(x)$ changes from **negative** on $(-1, 1)$ to **positive** on $(1, \infty)$, $f$ has a **local minimum** at $x = 1$, with value:
     $$
     f(1) = 1^3 - 3(1) = 1 - 3 = -2 \implies \text{local minimum at } (1, -2).
     $$

---

#### Step 4. Verify Each Interval Using One Simple Test Point

Evaluate $f'(x) = 3(x - 1)(x + 1)$ at one convenient test point inside each open interval:

1. **Interval $(-\infty, -1)$ — Choose $x = -2$:**
   $$
   f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = +9 > 0
   $$
   Since $f'(-2) > 0$, $f$ is **strictly increasing** on $(-\infty, -1)$.

2. **Interval $(-1, 1)$ — Choose $x = 0$:**
   $$
   f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0
   $$
   Since $f'(0) < 0$, $f$ is **strictly decreasing** on $(-1, 1)$.

3. **Interval $(1, \infty)$ — Choose $x = 2$:**
   $$
   f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = +9 > 0
   $$
   Since $f'(2) > 0$, $f$ is **strictly increasing** on $(1, \infty)$.

Because the signs of $f'$ follow the sequence **$+\;\longrightarrow\;0\;\longrightarrow\;-\;\longrightarrow\;0\;\longrightarrow\;+$** across $x = -1$ and $x = 1$, the test-point calculations confirm that $x = -1$ is a **local maximum** and $x = 1$ is a **local minimum**.
