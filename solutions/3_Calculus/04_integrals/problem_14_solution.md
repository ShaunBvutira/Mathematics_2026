### Problem 14. A Piecewise-Defined Function

#### Question

Let

$$f(x) = \begin{cases} x + 1, & -1 \le x < 1, \\ 2, & 1 \le x \le 3. \end{cases}$$

Sketch the graph, decide where to split the integral, compute

$$\int_{-1}^{3} f(x)\,dx,$$

and verify the result geometrically.

---

### Solution

#### Step 1. Understand the Definition and Sketch the Graph

The function $f(x)$ is defined by two formulas over the domain $[-1, 3]$:

1. **First piece ($-1 \le x < 1$):** $f(x) = x + 1$
   - This is a straight line segment with slope $1$ and $y$-intercept $(0, 1)$.
   - At $x = -1$, $f(-1) = -1 + 1 = 0$, so $(-1, 0)$ is included (closed dot).
   - As $x \to 1^-$, $f(x) \to 1 + 1 = 2$, so $(1, 2)$ is an open boundary for this branch.

2. **Second piece ($1 \le x \le 3$):** $f(x) = 2$
   - This is a horizontal line segment at height $y = 2$.
   - At $x = 1$, $f(1) = 2$, filling in the point $(1, 2)$ (closed dot).
   - At $x = 3$, $f(3) = 2$, giving $(3, 2)$ (closed dot).

Because the two branches connect seamlessly at $(1, 2)$ and $f(x) \ge 0$ everywhere on $[-1, 3]$, the definite integral equals the exact geometric area under the graph.

```text
                       y
                       ^
                     2 +         *---------------*  (3, 2)
                       |       / |               |
                       |     /   |               |
                     1 +   *     |  Rectangle    |
                       | /  Tri  |   A2 = 4      |
                       |/ A1 = 2 |               |
  ----------+----------+---------+---------------+-----> x
           -1          0         1               3
