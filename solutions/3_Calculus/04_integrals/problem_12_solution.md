### Problem 12. Symmetry, Sign, and Absolute Value

#### Question

Compare

$$\int_{-2}^{2} x\,dx$$

and

$$\int_{-2}^{2} \vert{}x\vert{}\,dx.$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

---

### Solution

#### Step 1. Symmetry Analysis, Sketches, and Predictions (Before Calculating)

Notice that the integration interval $[-2, 2]$ is **symmetric about the origin $x = 0$**:

1. **First Integral: $\int_{-2}^{2} x\,dx$ (Odd Function — Net Signed Area)**
   - **Symmetry:** The integrand $f(x) = x$ is an **odd function**, because:
     $$f(-x) = -x = -f(x).$$
   - **Sketch and geometric meaning:** On $[-2, 0]$, the line $y = x$ lies **below** the $x$-axis, forming a right triangle of base $2$ and height $2$ with **negative signed area** $-\frac{1}{2}(2)(2) = -2$. On $[0, 2]$, the line lies **above** the $x$-axis, forming a congruent right triangle with **positive signed area** $+\frac{1}{2}(2)(2) = +2$.
   - **Prediction:** Because the negative signed area on $[-2, 0]$ and the positive signed area on $[0, 2]$ are equal in magnitude and opposite in sign, they cancel out completely:
     $$\int_{-2}^{2} x\,dx = 0.$$

2. **Second Integral: $\int_{-2}^{2} \vert{}x\vert{}\,dx$ (Even Function — Total Unsigned Area)**
   - **Symmetry:** The integrand $g(x) = \vert{}x\vert{}$ is an **even function**, because:
     $$g(-x) = \vert{}-x\vert{} = \vert{}x\vert{} = g(x).$$
   - **Sketch and geometric meaning:** Taking the absolute value reflects the left half ($-2 \le x < 0$) across the $x$-axis into the upper half-plane, creating a V-shaped graph that stays **nonnegative** everywhere ($\vert{}x\vert{} \ge 0$). Both $[-2, 0]$ and $[0, 2]$ form congruent right triangles **above** the $x$-axis, each of base $2$, height $2$, and positive area $\frac{1}{2}(2)(2) = 2$.
   - **Prediction:** By even symmetry, the total integral doubles the area on $[0, 2]$:
     $$\int_{-2}^{2} \vert{}x\vert{}\,dx = 2 \int_{0}^{2} x\,dx = 2 \cdot 2 = 4.$$

```text
  Integral 1: y = x (Odd Function)          Integral 2: y = |x| (Even Function)
  Net signed area = -2 + 2 = 0              Total geometric area = +2 + 2 = 4

                 y                                         y
                 ^                                         ^
               2 +       /|                  2 +  |\       /|
                 |      / |                    |  | \     / |
                 |     /  | (+)                |  |  \   /  |
                 |    / +2|                    |  |+2 \ / +2|
  ---------------+---*----+------> x        ---+--+----*----+-------> x
               -2|  /0    2                  -2|       0    2
                 | /                           |
              -2 +/  (-)                       | (Entirely above x-axis)
                 | -2                          |
