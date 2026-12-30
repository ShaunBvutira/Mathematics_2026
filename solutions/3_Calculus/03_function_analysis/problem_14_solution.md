### Problem 14. Reconstructing Information from the Derivative

#### Question

It is known that

$$f'(x) = (x - 1)(x + 2).$$

1. Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function.
2. Then, for

$$g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x,$$

verify that $g'(x) = (x - 1)(x + 2)$, and compare the specific graph with the earlier qualitative sketch.

---

### Part 1. Reconstructing $f(x)$ from $f'(x) = (x - 1)(x + 2)$

#### Step 1. Find the Critical Points

Set $f'(x) = 0$:

$$(x - 1)(x + 2) = 0 \implies x = -2 \quad \text{or} \quad x = 1.$$

These two points divide the real line into three open intervals:

$$(-\infty, -2), \qquad (-2, 1), \qquad (1, +\infty).$$

---

#### Step 2. Sign Table and Monotonicity

Evaluate the signs of the factors $(x + 2)$ and $(x - 1)$, and their product $f'(x)$, on each interval:

| Interval | Sign of $(x + 2)$ | Sign of $(x - 1)$ | Sign of $f'(x)$ | Behavior of $f(x)$ |
| :--- | :---: | :---: | :---: | :--- |
| $(-\infty, -2)$ | $-$ | $-$ | $+$ | Strictly increasing ($\nearrow$) |
| $x = -2$ | $0$ | $-$ | $0$ | Local maximum |
| $(-2, 1)$ | $+$ | $-$ | $-$ | Strictly decreasing ($\searrow$) |
| $x = 1$ | $+$ | $0$ | $0$ | Local minimum |
| $(1, +\infty)$ | $+$ | $+$ | $+$ | Strictly increasing ($\nearrow$) |

- **Strictly increasing:** $(-\infty, -2]$ and $[1, +\infty)$
- **Strictly decreasing:** $[-2, 1]$

---

#### Step 3. Locations of the Local Extrema

By the First Derivative Test:

- **At $x = -2$:** $f'(x)$ changes sign from $+$ to $-$, so $f(x)$ has a **local maximum** at $x = -2$.
- **At $x = 1$:** $f'(x)$ changes sign from $-$ to $+$, so $f(x)$ has a **local minimum** at $x = 1$.

*(Note: Without knowing a constant of integration or a specific point on the curve, we only know the $x$-coordinates of the extrema, not their $y$-values.)*

---

#### Step 4. Qualitative Sketch of $f(x)$

Since $f'(x)$ is an upward-opening quadratic, any antiderivative $f(x)$ is a cubic curve rising to a peak at $x = -2$, descending through an inflection point midway between the extrema (at $x = -\frac{1}{2}$, where $f''(x) = 2x + 1 = 0$), dipping to a valley at $x = 1$, and then rising indefinitely.

```text
                       y
                       ^
            .-*-.      |            /
          .'     '.    |           /
         /  x=-2   '.  |          /
        / (local max)'.|         /
       /               \        /
  ----+-----+----------+---+---/-----> x
           -2         0  '.1 .'
                           '-*'
                           x=1 (local min)
