### Problem 12. Several Rules at Once

#### Question

For

$$
f(x) = (x^2 + 1)^3 e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

---

### Solution

#### Step 1. Differentiation Plan

Inspect the structure of $f(x) = (x^2 + 1)^3 e^x$ from the outside in:

1. **Top-Level Structure — Product Rule:**
   The entire expression is a product of two differentiable functions:
   $$
   f(x) = u(x) \cdot v(x), \qquad \text{where } u(x) = (x^2 + 1)^3 \quad \text{and} \quad v(x) = e^x.
   $$
   Therefore, the **Product Rule** applies to the whole expression:
   $$
   f'(x) = u'(x)\,v(x) + u(x)\,v'(x).
   $$

2. **Inner Structure of the First Factor — Chain Rule (and Power + Sum Rules):**
   The first factor $u(x) = (x^2 + 1)^3$ is a composite function $g(h(x))$ with outer function $g(w) = w^3$ and inner polynomial $h(x) = x^2 + 1$. Thus, the **Chain Rule** (combined with the power rule) applies to differentiate $u(x)$:
   $$
   u'(x) = 3(x^2 + 1)^2 \cdot \frac{d}{dx}(x^2 + 1) = 3(x^2 + 1)^2 \cdot 2x = 6x(x^2 + 1)^2.
   $$

3. **Second Factor — Exponential Rule:**
   The second factor $v(x) = e^x$ differentiates directly to itself:
   $$
   v'(x) = e^x.
   $$

---

#### Step 2. Compute the Derivative

Substitute $u(x)$, $u'(x)$, $v(x)$, and $v'(x)$ into the Product Rule formula:

$$
\begin{aligned}
f'(x)
&= \frac{d}{dx}\bigl[(x^2 + 1)^3\bigr] \cdot e^x + (x^2 + 1)^3 \cdot \frac{d}{dx}\bigl[e^x\bigr] \\[6pt]
&= \bigl[3(x^2 + 1)^2 \cdot 2x\bigr] e^x + (x^2 + 1)^3 e^x \\[6pt]
&= 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x
\end{aligned}
$$

---

#### Step 3. Organize the Result by Factoring Out Common Factors

Both terms in $6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x$ share two common factors:
- the lowest power of the binomial factor: **$(x^2 + 1)^2$**, and
- the exponential factor: **$e^x$**.

Factor out $(x^2 + 1)^2 e^x$ from both terms:

$$
\begin{aligned}
f'(x)
&= (x^2 + 1)^2 e^x \bigl[6x + (x^2 + 1)\bigr] \\[6pt]
&= (x^2 + 1)^2 (x^2 + 6x + 1) e^x
\end{aligned}
$$

*(Note: Since the discriminant of the quadratic factor $x^2 + 6x + 1$ is $\Delta = 6^2 - 4(1)(1) = 32 > 0$, it has real roots $x = -3 \pm 2\sqrt{2}$ where $f'(x) = 0$, while $(x^2 + 1)^2 > 0$ and $e^x > 0$ everywhere on $\mathbb{R}$.)*
