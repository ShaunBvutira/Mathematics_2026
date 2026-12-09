### Problem 13. A Logarithm and an Asymptote

#### Question

Perform a complete analysis of

$$f(x) = \frac{\ln x}{x}, \qquad x > 0.$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

---

### Solution

#### Step 1. Domain, Continuity, Intercept, and Sign

1. **Domain:**
   The natural logarithm $\ln x$ requires $x > 0$, and the denominator $x$ is nonzero for all $x > 0$. Thus, the domain is:
   $$D_f = (0, \infty)$$
   On $(0, \infty)$, $f(x)$ is a quotient of smooth functions with nonzero denominator, so it is continuous and infinitely differentiable everywhere on its domain.

2. **Intercepts:**
   - **$y$-intercept:** None, because $x = 0$ is not in the domain $(0, \infty)$.
   - **$x$-intercept (zero):** Solve $f(x) = 0$:
     $$\frac{\ln x}{x} = 0 \iff \ln x = 0 \iff x = 1$$
     So the graph crosses the $x$-axis at the single point $(1, 0)$.

3. **Sign of $f(x)$ (since $x > 0$ everywhere on the domain):**
   - For $0 < x < 1$: $\ln x < 0 \implies f(x) < 0$ (graph lies below the $x$-axis).
   - At $x = 1$: $f(1) = 0$.
   - For $x > 1$: $\ln x > 0 \implies f(x) > 0$ (graph lies above the $x$-axis).

---

#### Step 2. Behavior at the Ends of the Domain (Asymptotes)

Examine the two boundary endpoints of $D_f = (0, \infty)$, namely $x \to 0^+$ and $x \to \infty$:

1. **Right-Hand Limit at $x = 0$ ($x \to 0^+$ — Vertical Asymptote):**
   As $x \to 0^+$, $\ln x \to -\infty$ while $\frac{1}{x} \to +\infty$. Both factors drive the product toward $-\infty$ (this is **not** an indeterminate form):
   $$\lim_{x \to 0^+} \frac{\ln x}{x} = \lim_{x \to 0^+} \left(\ln x \cdot \frac{1}{x}\right) = (-\infty)(+\infty) = -\infty$$
   - **Conclusion:** The vertical line **$x = 0$ (the $y$-axis)** is a **vertical asymptote**; as $x$ approaches $0$ from the right, $f(x)$ plunges steeply downward to $-\infty$.

2. **Limit at Infinity ($x \to \infty$ — Horizontal Asymptote):**
   As $x \to \infty$, both $\ln x \to \infty$ and $x \to \infty$, giving the indeterminate form $\frac{\infty}{\infty}$. Applying l'Hôpital's rule (or noting that logarithmic growth is strictly slower than any positive power $x^p$):
   $$\lim_{x \to \infty} \frac{\ln x}{x} \stackrel{\text{L'H}}{=} \lim_{x \to \infty} \frac{\frac{1}{x}}{1} = \lim_{x \to \infty} \frac{1}{x} = 0$$
   Moreover, for all $x > 1$, $\ln x > 0$ and $x > 0$, so $f(x) > 0$: the curve approaches $0$ strictly **from above**.
   - **Conclusion:** The horizontal line **$y = 0$ (the positive $x$-axis)** is a **horizontal asymptote** as $x \to \infty$.

---

#### Step 3. First Derivative, Monotonicity, and Global Maximum

Apply the Quotient Rule to $f(x) = \dfrac{\ln x}{x}$:

$$\begin{aligned} f'(x) &= \frac{\left(\frac{d}{dx}\ln x\right) \cdot x - (\ln x) \cdot \left(\frac{d}{dx} x\right)}{x^2} \\ &= \frac{\frac{1}{x} \cdot x - (\ln x) \cdot 1}{x^2} \\ &= \frac{1 - \ln x}{x^2} \end{aligned}$$

1. **Critical Points:**
   Since $x^2 > 0$ for all $x \in (0, \infty)$, $f'(x)$ exists everywhere on $(0, \infty)$, and $f'(x) = 0$ if and only if:
   $$1 - \ln x = 0 \iff \ln x = 1 \iff x = e \approx 2.718$$

2. **Sign of $f'(x)$ and Monotonicity Intervals:**
   - **On $(0, e)$:** $\ln x < 1 \implies 1 - \ln x > 0 \implies f'(x) > 0$, so $f$ is **strictly increasing**.
   - **On $(e, \infty)$:** $\ln x > 1 \implies 1 - \ln x < 0 \implies f'(x) < 0$, so $f$ is **strictly decreasing**.

3. **Local and Global Maximum:**
   Because $f$ increases strictly on $(0, e]$ and decreases strictly on $[e, \infty)$, $x = e$ is both the **unique local maximum** and the **global (absolute) maximum** on the entire domain $(0, \infty)$:
   $$f_{\max} = f(e) = \frac{\ln e}{e} = \frac{1}{e} \approx 0.3679$$
   Thus, the peak of the graph is at $\left(e,\; \dfrac{1}{e}\right) \approx (2.72,\; 0.37)$.

---

#### Step 4. Second Derivative, Concavity, and Inflection Point

Differentiate $f'(x) = \dfrac{1 - \ln x}{x^2}$ using the Quotient Rule:

$$\begin{aligned} f''(x) &= \frac{\left(-\frac{1}{x}\right) \cdot x^2 - (1 - \ln x) \cdot (2x)}{x^4} \\ &= \frac{-x - 2x + 2x\ln x}{x^4} \\ &= \frac{x(2\ln x - 3)}{x^4} \\ &= \frac{2\ln x - 3}{x^3} \end{aligned}$$

1. **Candidate Inflection Point:**
   Since $x^3 > 0$ on $(0, \infty)$, $f''(x) = 0$ if and only if:
   $$2\ln x - 3 = 0 \iff \ln x = \frac{3}{2} \iff x = e^{3/2} = e\sqrt{e} \approx 4.482$$

2. **Concavity Intervals:**
   - **On $(0, e^{3/2})$:** $\ln x < \frac{3}{2} \implies 2\ln x - 3 < 0 \implies f''(x) < 0$, so the graph is **concave down**. (Note that at the maximum $x = e$, $f''(e) = \frac{2(1) - 3}{e^3} = -\frac{1}{e^3} < 0$, confirming the maximum via the Second Derivative Test.)
   - **On $(e^{3/2}, \infty)$:** $\ln x > \frac{3}{2} \implies 2\ln x - 3 > 0 \implies f''(x) > 0$, so the graph is **concave up**.

3. **Inflection Point:**
   Because concavity changes from downward to upward across $x = e^{3/2}$, the graph has a single **inflection point** at:
   $$\left(e^{3/2},\; \frac{3}{2e^{3/2}}\right) \approx (4.48,\; 0.335)$$

---

#### Step 5. Summary Table and Sketch of $f(x) = \dfrac{\ln x}{x}$

| Interval / Point | $f(x)$ | $f'(x)$ | $f''(x)$ | Graph Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **$x \to 0^+$** | $\to -\infty$ | $\to +\infty$ | $\to -\infty$ | Vertical asymptote at $x = 0$ |
| **$(0, 1)$** | $< 0$ | $> 0$ | $< 0$ | Below $x$-axis, increasing, concave down |
| **$x = 1$** | $0$ | $1$ | $-3$ | $x$-intercept $(1, 0)$ (crosses at $45^\circ$ slope) |
| **$(1, e)$** | $> 0$ | $> 0$ | $< 0$ | Above $x$-axis, increasing, concave down |
| **$x = e$** | $\dfrac{1}{e} \approx 0.37$ | $0$ | $-\dfrac{1}{e^3} < 0$ | **Global maximum** at $\left(e, \frac{1}{e}\right)$ |
| **$(e, e^{3/2})$** | $> 0$ | $< 0$ | $< 0$ | Decreasing, concave down |
| **$x = e^{3/2}$** | $\dfrac{3}{2e^{3/2}} \approx 0.33$ | $-\dfrac{1}{2e^3} < 0$ | $0$ | **Inflection point** at $\left(e^{3/2}, \frac{3}{2e^{3/2}}\right)$ |
| **$(e^{3/2}, \infty)$** | $> 0$ | $< 0$ | $> 0$ | Decreasing, concave up |
| **$x \to \infty$** | $\to 0^+$ | $\to 0^-$ | $\to 0^+$ | Horizontal asymptote $y = 0$ (from above) |

```text
          y
          ^
          |          (e, 1/e) ~ (2.72, 0.37) [Global Max]
     0.37 +            .-*-.
          |          .'     ' .   (e^(3/2), 3/(2e^(3/2))) ~ (4.48, 0.33)
     0.33 +         /          ' * .   [Inflection Point]
          |        /                ' - . _
        0 +-------*-------------------------' - - - - - -> x  (HA: y = 0)
          |     (1, 0)    e    e^(3/2)
          |      /
          |     /
          |    |   (VA: x = 0)
          |   v  (-infty)
