### Problem 14. A Piecewise-Defined Function

#### Question

Let

$$f(x) = \begin{cases} x + 1, & -1 \le x < 1, \\ 2, & 1 \le x \le 3. \end{cases}$$

Sketch the graph, decide where to split the integral, compute

$$\int_{-1}^{3} f(x)\,dx$$

and verify the result geometrically.

---

### Solution

#### Step 1. Sketch the Graph of $f(x)$ on $[-1, 3]$

Examine each piece of $f(x)$ across the interval $[-1, 3]$:

1. **First branch ($-1 \le x < 1$): $f(x) = x + 1$**
   - A straight line segment with slope $1$:
     - At $x = -1$: $f(-1) = -1 + 1 = 0$ (closed endpoint at $(-1, 0)$).
     - At $x = 0$: $f(0) = 0 + 1 = 1$ ($y$-intercept at $(0, 1)$).
     - As $x \to 1^-$: $f(x) \to 1 + 1 = 2$ (meets $(1, 2)$).

2. **Second branch ($1 \le x \le 3$): $f(x) = 2$**
   - A horizontal line segment at height $y = 2$ from $x = 1$ to $x = 3$:
     - At $x = 1$: $f(1) = 2$ (closed endpoint at $(1, 2)$, joining the first branch continuously with no jump).
     - At $x = 3$: $f(3) = 2$ (closed endpoint at $(3, 2)$).

```text
          y
          ^
        2 +           *-----------* (3, 2)
          |         .'| (1, 2)    |
        1 +       *   |           |
          |     .'|   |           |
        0 +----*--+---+-----------+----> x
             -1   0   1           3
              |<----->|<--------->|
               Triangle  Rectangle
