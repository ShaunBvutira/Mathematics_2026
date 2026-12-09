### Exercise 13. Fundamental Trigonometric Limit

#### Question

Using

$$
\lim_{x \to 0} \frac{\sin x}{x} = 1,
$$

compute

$$
\lim_{x \to 0} \frac{\sin 5x}{x}, \qquad \lim_{x \to 0} \frac{\sin 2x}{\sin 3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

---

### Solution

#### 1. First Limit: $\lim_{x \to 0} \frac{\sin 5x}{x}$

1. **Match the denominator to the argument $5x$ inside $\sin(5x)$:**
   Multiply the numerator and denominator by $5$ (for $x \neq 0$):
   $$
   \frac{\sin 5x}{x} = 5 \cdot \frac{\sin 5x}{5x}
   $$

2. **Substitute $u = 5x$ and apply the fundamental limit:**
   As $x \to 0$, we also have $u = 5x \to 0$ (with $u \neq 0$ whenever $x \neq 0$). Using the fundamental trigonometric limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$:
   $$
   \begin{aligned}
   \lim_{x \to 0} \frac{\sin 5x}{x}
   &= \lim_{x \to 0} \left(5 \cdot \frac{\sin 5x}{5x}\right) \\[6pt]
   &= 5 \cdot \lim_{x \to 0} \frac{\sin 5x}{5x} \\[6pt]
   &= 5 \cdot \lim_{u \to 0} \frac{\sin u}{u} \\[6pt]
   &= 5 \cdot 1 \\[6pt]
   &= 5
   \end{aligned}
   $$

---

#### 2. Second Limit: $\lim_{x \to 0} \frac{\sin 2x}{\sin 3x}$

1. **Isolate two copies of the fundamental limit template:**
   For $x \neq 0$ sufficiently close to $0$ (so $\sin 3x \neq 0$), divide both numerator and denominator by $x$, then insert the matching constants $2$ and $3$ so each sine expression has its exact argument in the denominator:
   $$
   \begin{aligned}
   \frac{\sin 2x}{\sin 3x}
   &= \frac{\dfrac{\sin 2x}{x}}{\dfrac{\sin 3x}{x}} \\[8pt]
   &= \frac{2 \cdot \dfrac{\sin 2x}{2x}}{3 \cdot \dfrac{\sin 3x}{3x}} \\[8pt]
   &= \frac{2}{3} \cdot \frac{\dfrac{\sin 2x}{2x}}{\dfrac{\sin 3x}{3x}}
   \end{aligned}
   $$

2. **Evaluate each standard limit separately using substitutions:**
   - Let $u = 2x$. As $x \to 0$, $u \to 0$, so:
     $$
     \lim_{x \to 0} \frac{\sin 2x}{2x} = \lim_{u \to 0} \frac{\sin u}{u} = 1
     $$
   - Let $v = 3x$. As $x \to 0$, $v \to 0$, so:
     $$
     \lim_{x \to 0} \frac{\sin 3x}{3x} = \lim_{v \to 0} \frac{\sin v}{v} = 1
     $$

3. **Apply the quotient rule for limits (valid since the denominator limit is $1 \neq 0$):**
   $$
   \begin{aligned}
   \lim_{x \to 0} \frac{\sin 2x}{\sin 3x}
   &= \frac{2}{3} \cdot \frac{\lim_{x \to 0} \dfrac{\sin 2x}{2x}}{\lim_{x \to 0} \dfrac{\sin 3x}{3x}} \\[8pt]
   &= \frac{2}{3} \cdot \frac{1}{1} \\[6pt]
   &= \frac{2}{3}
   \end{aligned}
   $$

---

#### Summary Table

| Limit Expression | Algebraic Reduction to $\frac{\sin u}{u}$ | Final Value |
| :--- | :--- | :--- |
| $\lim_{x \to 0} \dfrac{\sin 5x}{x}$ | $5 \cdot \dfrac{\sin 5x}{5x} \xrightarrow{u = 5x \to 0} 5 \cdot 1$ | **$5$** |
| $\lim_{x \to 0} \dfrac{\sin 2x}{\sin 3x}$ | $\dfrac{2}{3} \cdot \dfrac{(\sin 2x)/(2x)}{(\sin 3x)/(3x)} \xrightarrow{x \to 0} \dfrac{2}{3} \cdot \dfrac{1}{1}$ | **$\dfrac{2}{3}$** |
