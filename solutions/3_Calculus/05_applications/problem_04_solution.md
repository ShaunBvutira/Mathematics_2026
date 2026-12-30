### Problem 4. Area Between Curves (Completed Solution)

#### Question

Find the area of the region bounded by the graphs

$$y = x$$

and

$$y = x^2.$$

First find the intersection points and justify which function is greater on the relevant interval.

---

### Solution

#### Step 1. Find the Intersection Points

Set the two equations equal to each other:

$$x^2 = x$$

Move all terms to one side and factor:

$$x^2 - x = 0 \implies x(x - 1) = 0$$

This gives the intersection $x$-values:

$$x = 0 \qquad \text{and} \qquad x = 1$$

Substituting into $y = x$ yields the two intersection points $(0, 0)$ and $(1, 1)$. Thus, the bounded region lies over the interval $[0, 1]$.

---

#### Step 2. Justify That $x \ge x^2$ on $[0, 1]$

Examine the difference $x - x^2$ on $[0, 1]$:

$$x - x^2 = x(1 - x)$$

For every $x \in [0, 1]$, we have $x \ge 0$ and $1 - x \ge 0$, so their product satisfies:

$$x(1 - x) \ge 0 \implies x \ge x^2$$

*(Quick check at the interior point $x = \dfrac{1}{2}$: $x = \dfrac{1}{2}$ while $x^2 = \dfrac{1}{4}$, confirming $\dfrac{1}{2} > \dfrac{1}{4}$.)*

Therefore, on $[0, 1]$:
- **Upper function:** $y = x$
- **Lower function:** $y = x^2$

```text
          y
          ^
        1 +           * (1, 1)
          |         / |
          |       / .'|   Upper: y = x
          |     / .'  |   Lower: y = x^2
          |   / .'    |
        0 +--*--------+---------> x
             0        1
