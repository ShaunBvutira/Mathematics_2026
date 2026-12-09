### Problem 11. Derivative from the Definition

#### Question

Using only

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h},
$$

find the derivative of $f(x) = x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

---

### Solution

#### Step 1. Form the Difference Quotient

Given $f(x) = x^2$, evaluate $f(x + h)$ by replacing $x$ with $x + h$:

$$
f(x + h) = (x + h)^2 = x^2 + 2xh + h^2
$$

Substitute $f(x + h)$ and $f(x)$ into the difference quotient $\dfrac{f(x + h) - f(x)}{h}$ (for $h \neq 0$):

$$
\begin{aligned}
\frac{f(x + h) - f(x)}{h}
&= \frac{(x + h)^2 - x^2}{h} \\[6pt]
&= \frac{(x^2 + 2xh + h^2) - x^2}{h} \\[6pt]
&= \frac{2xh + h^2}{h}
\end{aligned}
$$

Factor $h$ out of the numerator and cancel the common factor $h$ (valid because in the limit $h \to 0$, we only consider $h \neq 0$):

$$
\begin{aligned}
\frac{2xh + h^2}{h}
&= \frac{h(2x + h)}{h} \\[6pt]
&= 2x + h \qquad (h \neq 0)
\end{aligned}
$$

---

#### Step 2. Evaluate the Limit as $h \to 0$

Now take the limit of the simplified expression as $h \to 0$:

$$
\begin{aligned}
f'(x)
&= \lim_{h \to 0} \frac{f(x + h) - f(x)}{h} \\[6pt]
&= \lim_{h \to 0} (2x + h) \\[6pt]
&= 2x + 0 \\[6pt]
&= 2x
\end{aligned}
$$

Thus, the derivative of $f(x) = x^2$ is:

$$
f'(x) = 2x
$$

---

#### Step 3. Compare the Result with the Power Rule

The **power rule** states that for any real exponent $n$,

$$
\frac{d}{dx}\left(x^n\right) = n x^{n - 1}.
$$

Applying the power rule to $f(x) = x^2$ (with $n = 2$) gives:

$$
f'(x) = 2 \cdot x^{2 - 1} = 2x^1 = 2x
$$

- **Comparison:** Both approaches produce the exact same derivative function $f'(x) = 2x$. The power rule is a fast shortcut formula derived in general via the binomial expansion $(x + h)^n = x^n + n x^{n-1}h + \binom{n}{2}x^{n-2}h^2 + \dots + h^n$, whereas the limit definition performs that cancellation directly for $n = 2$ from first principles.

---

#### Step 4. Indicate Where the Limit Is Used in the Calculation

The limit operation $h \to 0$ plays two essential roles in the calculation:

1. **Before taking the limit (justification for canceling $h$):**
   In the definition $\lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$, the symbol $h \to 0$ examines values of $h$ arbitrarily close to $0$ **with $h \neq 0$**. Because $h$ is strictly nonzero during the limiting process, dividing numerator and denominator by $h$ in $\frac{h(2x + h)}{h} = 2x + h$ is algebraically valid (whereas plugging in $h = 0$ directly into the unsimplified quotient produces the undefined $\frac{0}{0}$ form).

2. **In the final step (collapsing the residual $+h$ term):**
   Once the difference quotient is simplified to the continuous linear expression $2x + h$ (the slope of the secant line through $(x, x^2)$ and $(x + h, (x + h)^2)$), the limit $\lim_{h \to 0} (2x + h) = 2x + 0 = 2x$ is explicitly evaluated by letting the increment $h$ shrink to $0$. Geometrically, this turns the secant slope $2x + h$ into the instantaneous tangent slope $2x$.
