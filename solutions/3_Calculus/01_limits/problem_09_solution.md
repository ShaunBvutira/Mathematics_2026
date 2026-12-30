### Exercise 9. One-Sided Limits and an Asymptote

#### Question

Analyze the left-hand and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

---

### Solution

#### Step 1. Domain and Behavior Near $x = 2$

The denominator $x - 2$ vanishes when $x = 2$, so the function is undefined at $x = 2$ and its domain is:

$$D_f = (-\infty, 2) \cup (2, \infty)$$

Because the numerator is the nonzero constant $1$ while the denominator $x - 2$ approaches $0$, the magnitude $\left\vert{}\dfrac{1}{x - 2}\right\vert{}$ grows without bound as $x$ gets arbitrarily close to $2$. The sign of the fraction is determined entirely by the sign of $x - 2$.

---

#### Step 2. Left-Hand and Right-Hand Limits

1. **Left-hand limit ($x \to 2^-$):**
   When $x$ approaches $2$ from the **left** ($x < 2$), the difference $x - 2$ is **negative** and approaches $0$ ($x - 2 \to 0^-$). Dividing $+1$ by a very small negative number produces a very large negative number:
   $$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty$$

2. **Right-hand limit ($x \to 2^+$):**
   When $x$ approaches $2$ from the **right** ($x > 2$), the difference $x - 2$ is **positive** and approaches $0$ ($x - 2 \to 0^+$). Dividing $+1$ by a very small positive number produces a very large positive number:
   $$\lim_{x \to 2^+} \frac{1}{x - 2} = +\infty$$

| Side | Test Value $x$ | $x - 2$ | $f(x) = \dfrac{1}{x - 2}$ | Trend |
| :--- | :---: | :---: | :---: | :--- |
| **Left ($x \to 2^-$)** | $1.9$ | $-0.1$ | $-10$ | Goes to $-\infty$ |
| **Left ($x \to 2^-$)** | $1.99$ | $-0.01$ | $-100$ | Goes to $-\infty$ |
| **Right ($x \to 2^+$)** | $2.01$ | $+0.01$ | $+100$ | Goes to $+\infty$ |
| **Right ($x \to 2^+$)** | $2.1$ | $+0.1$ | $+10$ | Goes to $+\infty$ |

---

#### Step 3. Does the Two-Sided Limit Exist?

**No**, the two-sided limit $\lim_{x \to 2} \dfrac{1}{x - 2}$ **does not exist**, for two reasons:

1. Neither one-sided limit is a finite real number (both diverge to infinity).
2. Even as improper (infinite) limits, the two sides disagree in sign:
   $$\lim_{x \to 2^-} \frac{1}{x - 2} = -\infty \;\neq\; +\infty = \lim_{x \to 2^+} \frac{1}{x - 2}.$$

---

#### Step 4. Vertical Asymptote and Graph Interpretation

Because at least one of the one-sided limits at $x = 2$ is infinite ($\pm\infty$), the vertical line

$$x = 2$$

is a **vertical asymptote** of the graph of $f(x) = \dfrac{1}{x - 2}$.

- For $x < 2$, the graph stays strictly below the $x$-axis ($f(x) < 0$), passes through $(1, -1)$, and plunges steeply downward along the left side of $x = 2$ toward $-\infty$.
- For $x > 2$, the graph stays strictly above the $x$-axis ($f(x) > 0$), passes through $(3, 1)$, and shoots steeply upward along the right side of $x = 2$ toward $+\infty$.
- As $x \to \pm\infty$, $f(x) \to 0$, so the $x$-axis ($y = 0$) is a horizontal asymptote.

```text
                       y
                       ^         :
                       |         :  x = 2 (Vertical Asymptote)
                       |         : |
                       |         : |  y = 1/(x - 2)
                       |         : |
                       |         :  \
                       |         :   '-.
  ---------------------+----+----+------'----------> x
                       0    1    2  y = 0
                    '-.          :
                       \         :
                        |        :
                        |        :
                       |         :
                       |         :
