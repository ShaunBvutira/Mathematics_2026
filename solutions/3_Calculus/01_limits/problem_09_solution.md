### Exercise 9. One-Sided Limits and an Asymptote

#### Question

Analyze the left-hand and right-hand limits of

$$f(x) = \frac{1}{x - 2}$$

as $x \to 2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

---

### Solution

#### Step 1. Domain and One-Sided Limits as $x \to 2$

The function $f(x) = \frac{1}{x - 2}$ is defined for all $x \in \mathbb{R} \setminus \{2\}$. As $x \to 2$, the numerator stays fixed at $1$ while the denominator $x - 2$ approaches $0$, so the magnitude $\vert{}f(x)\vert{}$ grows without bound. The sign of $f(x)$ depends on which side of $2$ we approach from:

1. **Left-Hand Limit ($x \to 2^{-}$):**
   For $x < 2$, we have $x - 2 < 0$. As $x$ gets arbitrarily close to $2$ from the left (e.g., $x = 1.9 \implies f(1.9) = -10$; $x = 1.99 \implies f(1.99) = -100$; $x = 1.999 \implies f(1.999) = -1000$), we divide $+1$ by tiny negative numbers ($0^{-}$):

   $$\lim_{x \to 2^{-}} \frac{1}{x - 2} = -\infty$$

2. **Right-Hand Limit ($x \to 2^{+}$):**
   For $x > 2$, we have $x - 2 > 0$. As $x$ gets arbitrarily close to $2$ from the right (e.g., $x = 2.1 \implies f(2.1) = 10$; $x = 2.01 \implies f(2.01) = 100$; $x = 2.001 \implies f(2.001) = 1000$), we divide $+1$ by tiny positive numbers ($0^{+}$):

   $$\lim_{x \to 2^{+}} \frac{1}{x - 2} = +\infty$$

---

#### Step 2. Does the Two-Sided Limit Exist?

**No, the two-sided limit $\lim_{x \to 2} \frac{1}{x - 2}$ does not exist.**

1. A limit $\lim_{x \to 2} f(x) = L$ exists in $\mathbb{R}$ only if $f(x)$ approaches a single **finite** real number $L$, whereas $\vert{}f(x)\vert{} \to \infty$ as $x \to 2$.
2. Moreover, the left-hand and right-hand behaviors diverge in **opposite infinite directions** ($-\infty \neq +\infty$), so even an infinite two-sided limit does not exist.

---

#### Step 3. Sketch of the Graph and Identification of the Vertical Asymptote

The graph of $f(x) = \frac{1}{x - 2}$ is the standard hyperbola $y = \frac{1}{x}$ shifted $2$ units to the right:

```text
                y
                ^
                |          :  ^  (f(x) -> +infinity as x -> 2+)
              4 +          :  |
                |          :  |
              2 +          :   \
                |          :    * (3, 1)
              1 +          :     \
                |          :      * (4, 1/2)
  --------------+----+-----+------+----+----> x
             -1 |    0    1:     2    3    4
   (0, -1/2) *  |          :
             \  |          :
             -1 +    * (1, -1)
                |     \    :
             -2 +      |   :
                |      |   :
             -4 +      v   :
                |  (f(x) -> -infinity as x -> 2-)
                           x = 2 (Vertical Asymptote)