### Problem 11. Choose the Method First

#### Question

For each integral, first write which method you choose and how you recognize it, and then compute:

$$
\int \sin(3x)\,dx, \qquad \int x \ln x\,dx, \qquad \int \frac{x}{x^2 + 1}\,dx.
$$

---

### Solution

#### 1. First Integral: $\int \sin(3x)\,dx$

1. **Chosen Method and How to Recognize It:**
   - **Method:** **Linear $u$-Substitution** (reverse chain rule for a linear inner function).
   - **Recognition cue:** The integrand is a single elementary function $\sin(\cdot)$ composed with a **linear inner expression** $3x$ whose derivative is a constant ($\frac{d}{dx}(3x) = 3$). Whenever an integrand has the form $f(ax + b)$ with $a \neq 0$, substituting $u = ax + b$ replaces $dx$ by $\frac{1}{a}\,du$ and reduces the integral directly to a basic antiderivative formula.

2. **Calculation:**
   Let $u = 3x$. Then:
   $$
   du = 3\,dx \implies dx = \frac{1}{3}\,du
   $$
   Substitute into the integral:
   $$
   \begin{aligned}
   \int \sin(3x)\,dx
   &= \int \sin u \cdot \frac{1}{3}\,du \\[6pt]
   &= \frac{1}{3} \int \sin u\,du \\[6pt]
   &= \frac{1}{3}(-\cos u) + C \\[6pt]
   &= -\frac{1}{3}\cos(3x) + C
   \end{aligned}
   $$
   *(Quick differentiation check: $\frac{d}{dx}\left[-\frac{1}{3}\cos(3x) + C\right] = -\frac{1}{3}(-\sin(3x)) \cdot 3 = \sin(3x)$.)*

---

#### 2. Second Integral: $\int x \ln x\,dx$

1. **Chosen Method and How to Recognize It:**
   - **Method:** **Integration by Parts** ($\int u\,dv = uv - \int v\,du$).
   - **Recognition cue:** The integrand $x \ln x$ is a **product of two unrelated function families**—an algebraic polynomial $x$ and a logarithm $\ln x$—where neither factor is a constant multiple of the derivative of the other (so $u$-substitution does not work). Following the **LIATE** priority rule (**L**ogarithmic before **A**lgebraic), choose $u = \ln x$ because differentiating $\ln x$ eliminates the logarithm and replaces it with $\frac{1}{x}$, while integrating $dv = x\,dx$ produces a simple power $\frac{x^2}{2}$.

2. **Calculation:**
   Choose:
   $$
   \begin{aligned}
   u &= \ln x &\implies du &= \frac{1}{x}\,dx \\[6pt]
   dv &= x\,dx &\implies v &= \int x\,dx = \frac{x^2}{2}
   \end{aligned}
   $$
   Apply the integration by parts formula $\int u\,dv = uv - \int v\,du$ (valid on $(0, \infty)$):
   $$
   \begin{aligned}
   \int x \ln x\,dx
   &= (\ln x)\left(\frac{x^2}{2}\right) - \int \frac{x^2}{2} \cdot \frac{1}{x}\,dx \\[6pt]
   &= \frac{x^2}{2}\ln x - \frac{1}{2} \int x\,dx \\[6pt]
   &= \frac{x^2}{2}\ln x - \frac{1}{2}\left(\frac{x^2}{2}\right) + C \\[6pt]
   &= \frac{x^2}{2}\ln x - \frac{x^2}{4} + C
   \end{aligned}
   $$
   *(Quick differentiation check: $\frac{d}{dx}\left[\frac{x^2}{2}\ln x - \frac{x^2}{4} + C\right] = \left(x\ln x + \frac{x^2}{2}\cdot\frac{1}{x}\right) - \frac{x}{2} = x\ln x + \frac{x}{2} - \frac{x}{2} = x\ln x$.)*

---

#### 3. Third Integral: $\int \frac{x}{x^2 + 1}\,dx$

1. **Chosen Method and How to Recognize It:**
   - **Method:** **Nonlinear $u$-Substitution** (specifically, logarithmic derivative pattern $\int \frac{g'(x)}{g(x)}\,dx = \ln|g(x)| + C$).
   - **Recognition cue:** The integrand is a rational fraction where the numerator $x$ is **proportional to the derivative of the denominator** $x^2 + 1$:
     $$
     \frac{d}{dx}(x^2 + 1) = 2x
     $$
     Because the numerator contains $x\,dx = \frac{1}{2}(2x\,dx)$, substituting $u = x^2 + 1$ converts the entire integral into $\frac{1}{2}\int \frac{1}{u}\,du$.

2. **Calculation:**
   Let $u = x^2 + 1$. Then:
   $$
   du = 2x\,dx \implies x\,dx = \frac{1}{2}\,du
   $$
   Substitute into the integral:
   $$
   \begin{aligned}
   \int \frac{x}{x^2 + 1}\,dx
   &= \int \frac{1}{u} \cdot \frac{1}{2}\,du \\[6pt]
   &= \frac{1}{2} \int \frac{1}{u}\,du \\[6pt]
   &= \frac{1}{2}\ln|u| + C \\[6pt]
   &= \frac{1}{2}\ln(x^2 + 1) + C
   \end{aligned}
   $$
   *(Note: Since $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, the absolute value bars can be dropped cleanly to write $\ln(x^2 + 1)$. Quick differentiation check: $\frac{d}{dx}\left[\frac{1}{2}\ln(x^2 + 1) + C\right] = \frac{1}{2} \cdot \frac{2x}{x^2 + 1} = \frac{x}{x^2 + 1}$.)*

---

#### Summary Table

| Integral | Chosen Method | Key Recognition Clue | Antiderivative |
| :--- | :--- | :--- | :--- |
| $\int \sin(3x)\,dx$ | **Linear $u$-substitution** ($u = 3x$) | Elementary function of a linear inner term $ax + b$ | $-\dfrac{1}{3}\cos(3x) + C$ |
| $\int x \ln x\,dx$ | **Integration by parts** ($u = \ln x,\; dv = x\,dx$) | Product of algebraic and logarithmic terms with no inner derivative match | $\dfrac{x^2}{2}\ln x - \dfrac{x^2}{4} + C$ |
| $\int \dfrac{x}{x^2 + 1}\,dx$ | **$u$-substitution** ($u = x^2 + 1$) | Numerator $x$ is a constant multiple of the denominator's derivative $2x$ | $\dfrac{1}{2}\ln(x^2 + 1) + C$ |
