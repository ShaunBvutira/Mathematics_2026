### Problem 15. The Difference Quotient as a Check of the Derivative

#### Question

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0 + h) - f(x_0)}{h}
$$

for $h = 1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

---

### Solution

#### Step 1. Choose a Function and a Point $x_0$, and Compute $f'(x_0)$ Exactly

Select the function from **Problem 12**:

$$
f(x) = (x^2 + 1)^3 e^x
$$

and choose the point $x_0 = 1$, where $f$ is smooth (infinitely differentiable).

1. **Exact Function Value at $x_0 = 1$:**
   $$
   f(1) = (1^2 + 1)^3 e^1 = 2^3 e = 8e \approx 21.746255
   $$

2. **Exact Derivative at $x_0 = 1$:**
   From Problem 12, the derivative function is:
   $$
   f'(x) = (x^2 + 1)^2 (x^2 + 6x + 1) e^x
   $$
   Evaluating at $x_0 = 1$ gives:
   $$
   \begin{aligned}
   f'(1)
   &= (1^2 + 1)^2 (1^2 + 6(1) + 1) e^1 \\[6pt]
   &= 2^2 \cdot 8 \cdot e \\[6pt]
   &= 4 \cdot 8 \cdot e \\[6pt]
   &= 32e \approx 86.985019
   \end{aligned}
   $$

---

#### Step 2. Calculate the Difference Quotient for $h = 1$, $0.1$, and $0.01$

For $x_0 = 1$, the forward difference quotient is:

$$
Q(h) = \frac{f(1 + h) - f(1)}{h} = \frac{\bigl[(1 + h)^2 + 1\bigr]^3 e^{1 + h} - 8e}{h}
$$

1. **For $h = 1$:**
   - $f(1 + 1) = f(2) = (2^2 + 1)^3 e^2 = 5^3 e^2 = 125e^2 \approx 923.632012$
   - Difference quotient:
     $$
     Q(1) = \frac{f(2) - f(1)}{1} = 125e^2 - 8e \approx 923.632012 - 21.746255 = 901.885758
     $$

2. **For $h = 0.1$:**
   - $f(1 + 0.1) = f(1.1) = (1.1^2 + 1)^3 e^{1.1} = (2.21)^3 e^{1.1} = 10.793861 e^{1.1} \approx 32.426550$
   - Difference quotient:
     $$
     Q(0.1) = \frac{f(1.1) - f(1)}{0.1} \approx \frac{32.426550 - 21.746255}{0.1} = 106.802959
     $$

3. **For $h = 0.01$:**
   - $f(1 + 0.01) = f(1.01) = (1.01^2 + 1)^3 e^{1.01} = (2.0201)^3 e^{1.01} \approx 8.2442466 \cdot 2.7456010 \approx 22.633725$
   - Difference quotient:
     $$
     Q(0.01) = \frac{f(1.01) - f(1)}{0.01} \approx \frac{22.63372488 - 21.74625463}{0.01} = 88.747025
     $$

---

#### Step 3. Compare the Difference Quotients with $f'(1) = 32e$

| Step Size $h$ | Secant Line Endpoints | Difference Quotient $Q(h) = \dfrac{f(1 + h) - f(1)}{h}$ | Exact Derivative $f'(1) = 32e$ | Absolute Error $|Q(h) - f'(1)|$ | Relative Error |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$h = 1$** | $(1, f(1))$ and $(2, f(2))$ | $901.885758$ | $86.985019$ | $814.900739$ | $936.8\%$ |
| **$h = 0.1$** | $(1, f(1))$ and $(1.1, f(1.1))$ | $106.802959$ | $86.985019$ | $19.817940$ | $22.8\%$ |
| **$h = 0.01$** | $(1, f(1))$ and $(1.01, f(1.01))$ | $88.747025$ | $86.985019$ | $1.762007$ | $2.03\%$ |

- **Key numerical observation:**
  - At $h = 1$, the rapid exponential-and-polynomial growth of $(x^2 + 1)^3 e^x$ causes the secant slope over $[1, 2]$ ($901.89$) to overshoot the instantaneous tangent slope ($86.99$) by more than a factor of $10$.
  - Shrinking $h$ by factors of $10$ ($h = 0.1 \to 0.01$) cuts the error roughly by a factor of $10$ at each step ($19.82 \to 1.76$), bringing $Q(0.01) \approx 88.75$ within about $2\%$ of the exact derivative $32e \approx 86.99$. (This linear $O(h)$ error decay occurs because $Q(h) \approx f'(1) + \frac{1}{2}f''(1)h$.)

---

#### Step 4. Consistency with the Definition vs. Why Finite Checks Do Not Replace a Limit Proof

1. **Why Approaching a Single Number Is Consistent with the Definition of the Derivative:**
   By definition, the derivative at $x_0$ is the limit of secant slopes as the step size $h$ shrinks to $0$:
   $$
   f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}.
   $$
   Geometrically, each quotient $Q(h)$ is the slope of the secant line connecting $(x_0, f(x_0))$ and $(x_0 + h, f(x_0 + h))$. Because $f$ is differentiable at $x_0 = 1$, the secant lines rotate smoothly toward the unique tangent line at $(1, 8e)$ as $h \to 0$, so the numerical sequence $Q(1), Q(0.1), Q(0.01)$ steadily closes in on $f'(1) = 32e$.

2. **Why a Few Computations Do Not Replace a Limit Argument:**
   - **Only positive steps ($h > 0$) were tested:** Differentiability requires the **two-sided** limit $h \to 0$ (both $h \to 0^+$ and $h \to 0^-$) to exist and agree. For a piecewise function with a corner at $x_0$ (like $f(x) = |x|$ at $x_0 = 0$), testing $h = 1, 0.1, 0.01$ gives $1, 1, 1$, falsely suggesting $f'(0) = 1$ even though the left-hand difference quotients equal $-1$ and $f'(0)$ does not exist.
   - **Behavior for arbitrarily small $h$ ($0 < |h| < 0.01$) is unchecked:** Three sample points cannot rule out corners, vertical cusps, or high-frequency oscillations (such as $g(x) = f(x) + 10^{-5}\sin(10^6 x)$) that occur at scales smaller than $h = 0.01$.
   - **Floating-point cancellation error:** In numerical computation, taking $h$ too small (e.g., $h = 10^{-12}$) causes $f(x_0 + h) - f(x_0)$ to lose significant digits through subtractive cancellation, producing inaccurate numbers even when the analytical limit is exact.
   - **Exactness vs. approximation:** Numerical difference quotients give decimal approximations (like $88.75$), whereas an algebraic limit proof establishes the exact symbolic value $32e$ for **every** $\varepsilon > 0$ across all $0 < |h| < \delta$.
