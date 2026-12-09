### Exercise 12. Exponential Function Limit

#### Question

Compute

$$
\lim_{x \to 0} (1 + 3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

---

### Solution

#### Step 1. Identify the Indeterminate Form and the Fundamental Limit Connection

As $x \to 0$, the base $1 + 3x \to 1$ while the exponent $\frac{1}{x} \to \pm\infty$, producing the classic indeterminate form **$1^\infty$**.

Recall the fundamental Euler limit (from Exercise 5) defining the base $e$:

$$
\lim_{u \to 0} (1 + u)^{1/u} = e \qquad \left(\text{equivalently, } \lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e\right).
$$

To reduce $(1 + 3x)^{1/x}$ to this standard template, we match the inner perturbation **$3x$** with its exact reciprocal **$\frac{1}{3x}$** in the exponent.

---

#### Step 2. Apply the Algebraic Transformation and Substitution

1. **Rewrite the exponent to match the reciprocal of $3x$:**
   Multiply and divide the exponent $\frac{1}{x}$ by $3$:

   $$
   \begin{aligned}
   (1 + 3x)^{1/x}
   &= (1 + 3x)^{\frac{3}{3x}} \\
   &= \left[(1 + 3x)^{\frac{1}{3x}}\right]^3
   \end{aligned}
   $$

2. **Introduce the substitution $u = 3x$:**
   As $x \to 0$, we also have $u = 3x \to 0$ (and $u \neq 0$ whenever $x \neq 0$). Rewriting the inner expression in terms of $u$ gives:

   $$
   \lim_{x \to 0} (1 + 3x)^{\frac{1}{3x}} = \lim_{u \to 0} (1 + u)^{\frac{1}{u}} = e
   $$

3. **Use the continuity of the power function $g(t) = t^3$:**
   Because $g(t) = t^3$ is continuous everywhere on $\mathbb{R}$, we can pass the limit inside the outer cube:

   $$
   \begin{aligned}
   \lim_{x \to 0} (1 + 3x)^{1/x}
   &= \lim_{x \to 0} \left[(1 + 3x)^{\frac{1}{3x}}\right]^3 \\
   &= \left[\lim_{x \to 0} (1 + 3x)^{\frac{1}{3x}}\right]^3 \\
   &= \left[\lim_{u \to 0} (1 + u)^{\frac{1}{u}}\right]^3 \\
   &= e^3
   \end{aligned}
   $$

---

#### Step 3. Alternative Confirmation via Logarithms and the Standard Limit $\lim_{u \to 0} \frac{\ln(1 + u)}{u} = 1$

For $x$ sufficiently close to $0$ (specifically $1 + 3x > 0$), write $y = (1 + 3x)^{1/x}$ and take the natural logarithm:

$$
\ln y = \frac{\ln(1 + 3x)}{x} = 3 \cdot \frac{\ln(1 + 3x)}{3x}
$$

Using the standard logarithmic limit $\lim_{u \to 0} \frac{\ln(1 + u)}{u} = 1$ with $u = 3x \to 0$:

$$
\lim_{x \to 0} \ln y = 3 \cdot \lim_{u \to 0} \frac{\ln(1 + u)}{u} = 3 \cdot 1 = 3
$$

Exponentiating both sides via the continuous exponential function $\exp(t) = e^t$ confirms:

$$
\lim_{x \to 0} (1 + 3x)^{1/x} = e^3
$$

---

#### Summary of the Connection to Exercise 5

- **Exercise 5 template:** $\lim_{u \to 0} (1 + u)^{1/u} = e$ (the discrete sequence counterpart $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e$ extended to a continuous variable $u \to 0$).
- **Scaling effect of the coefficient $a = 3$:** Replacing $u$ by $3x$ makes the base approach $1$ three times faster relative to the exponent $\frac{1}{x}$. Rescaling the exponent as $\frac{1}{x} = 3 \cdot \frac{1}{3x}$ isolates the fundamental limit $e$ inside the brackets and raises it to the power $3$, yielding the general rule:
  $$
  \lim_{x \to 0} (1 + ax)^{1/x} = e^a \qquad (a \in \mathbb{R})
  $$
  which for $a = 3$ gives **$e^3$**.
