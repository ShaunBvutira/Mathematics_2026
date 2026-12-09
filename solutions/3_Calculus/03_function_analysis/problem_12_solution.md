### Problem 12. A Function with an Absolute Value

#### Question

Analyze

$$f(x) = \vert{}x^2 - 4\vert{}.$$

First sketch $x^2 - 4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

---

### Solution

#### Step 1. Analyze and Sketch the Base Function $g(x) = x^2 - 4$

Consider the inner quadratic function $g(x) = x^2 - 4$:

1. **Shape and symmetry:** An upward-opening parabola symmetric with respect to the $y$-axis ($g(-x) = g(x)$).
2. **Vertex (global minimum):** $(0, -4)$.
3. **$x$-intercepts (zeros):** Solve $x^2 - 4 = 0 \implies (x - 2)(x + 2) = 0$, giving $x = -2$ and $x = 2$.
4. **Sign intervals of $g(x)$:**
   - $g(x) > 0$ on $(-\infty, -2) \cup (2, \infty)$ (above the $x$-axis),
   - $g(x) = 0$ at $x = -2$ and $x = 2$ (on the $x$-axis),
   - $g(x) < 0$ on $(-2, 2)$ (below the $x$-axis).

```text
          Sketch of g(x) = x^2 - 4

                    y
                    ^
              \     |     /
               \    |    /
                \   |   /
  ---------------+--*--+---------------> x
              -2  \ | /  2
                   \|/
                    * (0, -4)  [Vertex]
