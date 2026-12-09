### Exercise 14. A $0/0$ Limit with Trigonometry

#### Question

Compute

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

---

### Solution

#### Step 1. Identify the Indeterminate Form

At $x = 0$, the numerator evaluates to $1 - \cos 0 = 1 - 1 = 0$ and the denominator evaluates to $0^2 = 0$, giving the indeterminate form **$\frac{0}{0}$**. To resolve it algebraically without l'Hôpital's rule, convert $1 - \cos x$ into a sine expression so that we can apply the fundamental trigonometric limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$.

---

#### Step 2. Method 1 — Using the Half-Angle Identity

1. **Apply the half-angle identity:**
   Recall the trigonometric identity $\cos(2\theta) = 1 - 2\sin^2\theta$. Setting $\theta = \frac{x}{2}$ gives:
   $$
   1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)
   $$

2. **Rewrite the quotient to isolate $\frac{\sin(x/2)}{x/2}$:**
   Substitute $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$ into the fraction and adjust the denominator from $x^2$ to $\left(\frac{x}{2}\right)^2 = \frac{x^2}{4}$:
   $$
   \begin{aligned}
   \frac{1 - \cos x}{x^2}
   &= \frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} \\[8pt]
   &= \frac{2\sin^2\left(\frac{x}{2}\right)}{4 \cdot \left(\frac{x}{2}\right)^2} \\[8pt]
   &= \frac{1}{2} \left(\frac{\sin(x/2)}{x/2}\right)^2
   \end{aligned}
   $$

3. **Substitute $u = \frac{x}{2}$ and evaluate the limit:**
   As $x \to 0$, we also have $u = \frac{x}{2} \to 0$ (with $u \neq 0$ whenever $x \neq 0$). Using the fundamental limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$ and the continuity of squaring:
   $$
   \begin{aligned}
   \lim_{x \to 0} \frac{1 - \cos x}{x^2}
   &= \lim_{x \to 0} \left[\frac{1}{2} \left(\frac{\sin(x/2)}{x/2}\right)^2\right] \\[8pt]
   &= \frac{1}{2} \left(\lim_{u \to 0} \frac{\sin u}{u}\right)^2 \\[8pt]
   &= \frac{1}{2} \cdot 1^2 \\[8pt]
   &= \frac{1}{2}
   \end{aligned}
   $$

---

#### Step 3. Method 2 (Alternative) — Conjugate Multiplication and the Pythagorean Identity

We can obtain the same result by multiplying numerator and denominator by the conjugate $1 + \cos x$ and using $\sin^2 x + \cos^2 x = 1$:

$$
\begin{aligned}
\frac{1 - \cos x}{x^2}
&= \frac{(1 - \cos x)(1 + \cos x)}{x^2(1 + \cos x)} \\[8pt]
&= \frac{1 - \cos^2 x}{x^2(1 + \cos x)} \\[8pt]
&= \frac{\sin^2 x}{x^2(1 + \cos x)} \\[8pt]
&= \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x}
\end{aligned}
$$

Taking the limit as $x \to 0$ (using $\lim_{x \to 0} \frac{\sin x}{x} = 1$ and the continuity of $\cos x$ at $0$, where $\cos 0 = 1$):

$$
\begin{aligned}
\lim_{x \to 0} \frac{1 - \cos x}{x^2}
&= \left(\lim_{x \to 0} \frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos 0} \\[8pt]
&= 1^2 \cdot \frac{1}{1 + 1} \\[8pt]
&= \frac{1}{2}
\end{aligned}
$$

---

#### Final Result

$$
\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2}
$$
