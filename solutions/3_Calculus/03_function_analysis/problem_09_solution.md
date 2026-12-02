### Problem 9. An Oblique Asymptote

#### Question

Analyze the asymptotes of

$$
f(x) = \frac{x^2 + 1}{x - 1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

---

### Solution

#### Step 1. Domain and Vertical Asymptote

1. **Domain:**
   The denominator vanishes at $x - 1 = 0 \implies x = 1$, so the domain is $D_f = \mathbb{R} \setminus \{1\}$.

2. **Vertical Asymptote at $x = 1$:**
   At $x = 1$, the numerator is $1^2 + 1 = 2 \neq 0$, so there is no cancellation. Checking the one-sided limits around $x = 1$:
   - As $x \to 1^{-}$ ($x - 1 < 0$):
     $$
     \lim_{x \to 1^{-}} \frac{x^2 + 1}{x - 1} = -\infty
     $$
   - As $x \to 1^{+}$ ($x - 1 > 0$):
     $$
     \lim_{x \to 1^{+}} \frac{x^2 + 1}{x - 1} = +\infty
     $$

   Hence, the line **$x = 1$** is the unique **vertical asymptote**.

---

#### Step 2. Polynomial Long Division

Because $\deg(x^2 + 1) = 2$ exceeds $\deg(x - 1) = 1$ by $1$, $f(x)$ has **no horizontal asymptote** ($\lim_{x \to \pm\infty} f(x) = \pm\infty$) and instead has an **oblique (slant) asymptote**.

Carry out polynomial long division of $x^2 + 0x + 1$ by $x - 1$ step by step:

1. **First term of quotient:** Divide the leading term $x^2$ by $x$ to get $x$. Multiply $x(x - 1) = x^2 - x$ and subtract from $x^2 + 0x + 1$:
   $$
   (x^2 + 0x + 1) - (x^2 - x) = x + 1
   $$

2. **Second term of quotient:** Divide the new leading term $x$ by $x$ to get $+1$. Multiply $1(x - 1) = x - 1$ and subtract from $x + 1$:
   $$
   (x + 1) - (x - 1) = 2
   $$

3. **Remainder:** Since $\deg(2) = 0 < \deg(x - 1) = 1$, the division stops with **quotient $q(x) = x + 1$** and **remainder $2$**:

   $$
   \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1} \qquad (x \neq 1)
   $$

---

#### Step 3. State and Explain the Oblique Asymptote

1. **Equation of the Oblique Asymptote:**
   The oblique asymptote is the linear quotient:

   $$
   y = x + 1
   $$

2. **Why $y = x + 1$ Is the Oblique Asymptote (and Why the Remainder Term Vanishes):**
   From the completed division $f(x) = (x + 1) + \frac{2}{x - 1}$, the vertical distance between the graph $y = f(x)$ and the line $y = x + 1$ at any $x \neq 1$ is equal to the remainder term:

   $$
   f(x) - (x + 1) = \frac{2}{x - 1}
   $$

   - **Why $\frac{2}{x - 1} \to 0$ as $|x| \to \infty$:** In the fraction $\frac{2}{x - 1}$, the numerator is the fixed constant $2$, while the denominator's magnitude $|x - 1|$ grows arbitrarily large as $|x| \to \infty$ (since $|x - 1| \ge |x| - 1 \to \infty$). Dividing a constant by an unboundedly large quantity forces the remainder term to zero:
     $$
     \lim_{x \to +\infty} \frac{2}{x - 1} = 0 \qquad \text{and} \qquad \lim_{x \to -\infty} \frac{2}{x - 1} = 0
     $$
   - **Geometric Interpretation:** Because $\lim_{x \to \pm\infty} [f(x) - (x + 1)] = 0$, the graph of $f(x)$ merges arbitrarily closely with the straight line **$y = x + 1$** in both directions:
     - For $x > 1$, $\frac{2}{x - 1} > 0$, so $f(x) > x + 1$ and the curve approaches $y = x + 1$ **from above** as $x \to +\infty$.
     - For $x < 1$, $\frac{2}{x - 1} < 0$, so $f(x) < x + 1$ and the curve approaches $y = x + 1$ **from below** as $x \to -\infty$.

---

#### Summary of Asymptotes

| Asymptote Type | Equation | Justification |
| :--- | :--- | :--- |
| **Vertical asymptote** | $x = 1$ | $\lim_{x \to 1^{-}} f(x) = -\infty$ and $\lim_{x \to 1^{+}} f(x) = +\infty$ |
| **Horizontal asymptote** | None | $\lim_{x \to \pm\infty} f(x) = \pm\infty$ |
| **Oblique asymptote** | $y = x + 1$ | $f(x) = x + 1 + \frac{2}{x - 1}$ and $\lim_{x \to \pm\infty} \frac{2}{x - 1} = 0$ |