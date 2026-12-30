### Problem 12. Symmetry, Sign, and Absolute Value

#### Question

Compare

$$\int_{-2}^{2} x\,dx \qquad \text{and} \qquad \int_{-2}^{2} \vert{}x\vert{}\,dx.$$

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

---

### Solution

#### Step 1. Predictions from Symmetry and Sketches (Before Calculating)

Both integrals are evaluated over the symmetric interval $[-2, 2]$.

1. **First function: $f(x) = x$ (Odd function)**
   - **Symmetry check:** $f(-x) = -x = -f(x)$, so the graph is symmetric about the **origin**.
   - **Prediction:** On $[-2, 0]$, the region forms a triangle of base $2$ and height $2$ **below** the $x$-axis (signed area $-2$). On $[0, 2]$, it forms an identical triangle **above** the $x$-axis (signed area $+2$). Because the two signed areas are equal in magnitude and opposite in sign, they will **cancel out completely**, giving:
     $$\int_{-2}^{2} x\,dx = 0.$$

```text
                       y
                       ^
                     2 +           * (2, 2)
                       |         / |
                       |       /   |  Area = +2 (above x-axis)
                       |     /     |
  ----------+----------+---+-------+-----> x
           -2          0           2
            |  Area = -2 (below x-axis)
    (-2,-2) * .'
