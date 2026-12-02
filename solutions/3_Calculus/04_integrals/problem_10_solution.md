### Problem 10. Definite Integral and Checking the Result

#### Question

Before carrying out the exact calculation, estimate the possible range of values of the integral

$$
\int_{0}^{2} (x^2 + 1) \, dx,
$$

using

$$
1 \le x^2 + 1 \le 5
$$

on $[0, 2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

---

### Solution

#### Step 1. Estimate the Range of the Integral Before Computing It

Apply the **Comparison (Boundedness) Property of Definite Integrals**: if a continuous function $f(x)$ satisfies $m \le f(x) \le M$ for all $x \in [a, b]$ with $a \le b$, then

$$
m(b - a) \le \int_{a}^{b} f(x) \, dx \le M(b - a).
$$

Here, $f(x) = x^2 + 1$, $a = 0$, $b = 2$ (so the interval width is $b - a = 2 - 0 = 2$), the lower bound is $m = 1$ (attained at $x = 0$), and the upper bound is $M = 5$ (attained at $x = 2$):

$$
\begin{aligned}
1 \cdot (2 - 0) &\le \int_{0}^{2} (x^2 + 1) \, dx \le 5 \cdot (2 - 0) \\
2 &\le \int_{0}^{2} (x^2 + 1) \, dx \le 10
\end{aligned}
$$

*(Geometrically, since $x^2 + 1 > 0$ on $[0, 2]$, the area under $y = x^2 + 1$ over $[0, 2]$ contains a rectangle of base $2$ and height $1$ (area $2$) and fits inside a rectangle of base $2$ and height $5$ (area $10$).)*

Before integrating, we know the exact value must lie in:

$$
\left[2,\; 10\right]
$$

---

#### Step 2. Compute the Definite Integral Exactly

Find an antiderivative of $f(x) = x^2 + 1$ and evaluate from $x = 0$ to $x = 2$ using the Fundamental Theorem of Calculus:

$$
\begin{aligned}
\int_{0}^{2} (x^2 + 1) \, dx
&= \left[ \frac{x^3}{3} + x \right]_{0}^{2} \\
&= \left( \frac{2^3}{3} + 2 \right) - \left( \frac{0^3}{3} + 0 \right) \\
&= \left( \frac{8}{3} + 2 \right) - 0 \\
&= \frac{8}{3} + \frac{6}{3} \\
&= \frac{14}{3} = 4\frac{2}{3} \approx 4.67
\end{aligned}
$$

---

#### Step 3. Compare the Exact Result with the Earlier Estimate

Compare $\frac{14}{3} \approx 4.67$ against the interval $[2, 10]$:

$$
2 < \frac{14}{3} \approx 4.67 < 10
$$

- The exact value $\frac{14}{3}$ sits comfortably inside the predicted range $[2, 10]$ (and is strictly between $2$ and $10$ because $x^2 + 1$ is neither identically $1$ nor identically $5$ on $[0, 2]$).
- Because $f(x) = x^2 + 1$ is concave up, its graph bends below the line segment connecting $(0, 1)$ and $(2, 5)$, which explains why $\frac{14}{3} \approx 4.67$ lies below the midpoint $\frac{2 + 10}{2} = 6$ of the bounding interval.

---

#### Step 4. Explain What Type of Computational Error Such a Check Can Detect

A pre-computation bounding estimate ($m(b - a) \le \int_a^b f(x)\,dx \le M(b - a)$) is a **gross-error and range-violation check**: it immediately flags any mistake that pushes the calculated result **strictly outside $[2, 10]$** (or onto a boundary when the integrand is non-constant).

1. **Errors Detected by the Bound $[2, 10]$ (Out-of-Range Results):**
   - **Sign or reversed-limit errors:** Subtracting $F(0) - F(2)$ gives $-\frac{14}{3} < 2$, which immediately violates the positivity bound whenever $f(x) > 0$.
   - **Missing the factor $\frac{1}{3}$ (or forgetting to divide by the new exponent):** Integrating $x^2 + 1$ as $x^3 + x$ gives $[x^3 + x]_{0}^{2} = 8 + 2 = 10$, which hits the extreme upper bound—impossible for a continuous non-constant function on $[0, 2]$.
   - **Wrong upper-limit evaluation or scaling mistakes:** Plugging in $x = 3$ instead of $x = 2$ gives $\frac{27}{3} + 3 = 12 > 10$; multiplying instead of dividing by $3$ gives $[3x^3 + x]_{0}^{2} = 26 > 10$.
   - **Dropping the $+1$ term over $[0, 2]$:** Wait—if someone integrates only $x^2$ to get $\left[\frac{x^3}{3}\right]_{0}^{2} = \frac{8}{3} \approx 2.67$, notice that $2.67 \in [2, 10]$, so the bound alone does **not** catch it! (By contrast, if someone drops $x^2$ and integrates only $1$ incorrectly as $[x]_{0}^{1} = 1 < 2$, or gets $0$, that falls below $2$ and is caught.)

2. **Limitation — In-Range Errors Require Another Check:**
   Because the bounding inequality only tests whether the result falls inside $[2, 10]$, **any mistake whose output happens to land inside $(2, 10)$ passes the bound check undetected**:
   - Differentiating instead of integrating gives $[2x]_{0}^{2} = 4 \in (2, 10)$.
   - Dropping the $+1$ term gives $\left[\frac{x^3}{3}\right]_{0}^{2} = \frac{8}{3} \approx 2.67 \in (2, 10)$.
   - Minor fraction or substitution slips, such as $\frac{2^2}{3} + 2 = \frac{10}{3} \approx 3.33 \in (2, 10)$ or $\frac{8}{3} + 4 = \frac{20}{3} \approx 6.67 \in (2, 10)$.

   To catch these **in-range errors**, a second independent verification is required—most directly **differentiating the antiderivative** to confirm $\frac{d}{dx}\left(\frac{x^3}{3} + x\right) = x^2 + 1$, or comparing against a tighter geometric approximation (such as the trapezoidal rule $\frac{1 + 5}{2} \cdot 2 = 6$, which provides a strict upper bound for a concave-up function).