### Problem 11. Choose the Method First

#### Question

For each integral, first write which method you choose and how you recognize it, and then compute:

$$
\int \sin(3x)\,dx, \qquad \int x \ln x\,dx, \qquad \int \frac{x}{\sqrt{x^2 + 1}}\,dx.
$$

---

### 1. $\displaystyle \int \sin(3x)\,dx$

#### Method and Recognition

- **Chosen Method:** Linear $u$-substitution (reverse chain rule for a linear inner function).
- **How to Recognize It:** The integrand is a composite function $\sin(3x)$ whose outer function $\sin(u)$ has a known elementary antiderivative ($-\cos u$) and whose inner function $u = 3x$ is linear, so its derivative $u' = 3$ is just a nonzero constant.

#### Step-by-Step Calculation

Let:

$$
u = 3x \implies du = 3\,dx \implies dx = \frac{1}{3}\,du
$$

Substitute into the integral and evaluate:

$$
\begin{aligned}
\int \sin(3x)\,dx
&= \int \sin(u) \cdot \frac{1}{3}\,du \\[6pt]
&= \frac{1}{3} \int \sin(u)\,du \\[6pt]
&= \frac{1}{3}(-\cos u) + C \\[6pt]
&= -\frac{1}{3}\cos(3x) + C
\end{aligned}
$$

*(Quick check by differentiating: $\dfrac{d}{dx}\left(-\dfrac{1}{3}\cos(3x) + C\right) = -\dfrac{1}{3}\big(-\sin(3x) \cdot 3\big) = \sin(3x)$.)*

---

### 2. $\displaystyle \int x \ln x\,dx$

#### Method and Recognition

- **Chosen Method:** Integration by Parts:
  $$
  \int u\,dv = u v - \int v\,du.
  $$
- **How to Recognize It:** The integrand is a **product** of two different types of functions—an algebraic power ($x$) and a logarithm ($\ln x$)—and neither factor is the derivative (up to a constant) of the other, so simple substitution does not work. Differentiating $\ln x$ eliminates the logarithm and produces a simple algebraic function ($\frac{1}{x}$).

#### Step-by-Step Calculation

Choose $u$ and $dv$ (following the LIATE rule—Logarithmic before Algebraic):

$$
\begin{aligned}
u &= \ln x &\implies du &= \frac{1}{x}\,dx \\[4pt]
dv &= x\,dx &\implies v &= \frac{x^2}{2}
\end{aligned}
$$

Apply the integration by parts formula:

$$
\begin{aligned}
\int x \ln x\,dx
&= \left(\ln x\right)\left(\frac{x^2}{2}\right) - \int \frac{x^2}{2} \cdot \frac{1}{x}\,dx \\[6pt]
&= \frac{x^2}{2}\ln x - \frac{1}{2}\int x\,dx \\[6pt]
&= \frac{x^2}{2}\ln x - \frac{1}{2}\left(\frac{x^2}{2}\right) + C \\[6pt]
&= \frac{x^2}{2}\ln x - \frac{x^2}{4} + C
\end{aligned}
$$

*(Note: The domain of $\ln x$ requires $x > 0$. Quick check by differentiating: $\dfrac{d}{dx}\left(\dfrac{x^2}{2}\ln x - \dfrac{x^2}{4} + C\right) = x\ln x + \dfrac{x^2}{2}\cdot\dfrac{1}{x} - \dfrac{x}{2} = x\ln x$.)*

---

### 3. $\displaystyle \int \frac{x}{\sqrt{x^2 + 1}}\,dx$

#### Method and Recognition

- **Chosen Method:** $u$-substitution (power rule pattern $\int u^{-1/2}\,du$).
- **How to Recognize It:** The integrand contains a composite radical $\sqrt{x^2 + 1}$ in the denominator, and the derivative of the inner expression $x^2 + 1$ is $2x$, which matches the numerator $x$ up to the constant factor $2$.

#### Step-by-Step Calculation

Let:

$$
u = x^2 + 1 \implies du = 2x\,dx \implies x\,dx = \frac{1}{2}\,du
$$

Substitute into the integral, rewrite the square root as a power $u^{-1/2}$, and evaluate:

$$
\begin{aligned}
\int \frac{x}{\sqrt{x^2 + 1}}\,dx
&= \int \frac{1}{\sqrt{u}} \cdot \frac{1}{2}\,du \\[6pt]
&= \frac{1}{2} \int u^{-1/2}\,du \\[6pt]
&= \frac{1}{2} \cdot \frac{u^{1/2}}{1/2} + C \\[6pt]
&= u^{1/2} + C \\[6pt]
&= \sqrt{x^2 + 1} + C
\end{aligned}
$$

#### Verification by Differentiation

Apply the Chain Rule to $\sqrt{x^2 + 1} + C = (x^2 + 1)^{1/2} + C$:

$$
\begin{aligned}
\frac{d}{dx}\left(\sqrt{x^2 + 1} + C\right)
&= \frac{1}{2}(x^2 + 1)^{-1/2} \cdot \frac{d}{dx}(x^2 + 1) + 0 \\[6pt]
&= \frac{1}{2\sqrt{x^2 + 1}} \cdot (2x) \\[6pt]
&= \frac{x}{\sqrt{x^2 + 1}}
\end{aligned}
$$

This matches the original integrand exactly.

---

### Summary Table

| Integral | Chosen Method | Key Recognition Clue | Final Result |
| :--- | :--- | :--- | :--- |
| $\displaystyle \int \sin(3x)\,dx$ | Linear $u$-substitution | Composite function with linear inner term $3x$ | $-\dfrac{1}{3}\cos(3x) + C$ |
| $\displaystyle \int x \ln x\,dx$ | Integration by parts | Product of algebraic and logarithmic functions | $\dfrac{x^2}{2}\ln x - \dfrac{x^2}{4} + C$ |
| $\displaystyle \int \frac{x}{\sqrt{x^2 + 1}}\,dx$ | $u$-substitution (power rule) | Numerator $x$ is a constant multiple of $(x^2+1)' = 2x$ | $\sqrt{x^2 + 1} + C$ |
