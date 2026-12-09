### Exercise 12. Intersection Line of Two Planes

#### Question

Find a parametric equation of the line that is the intersection of

$$
\begin{cases}
x + y + z = 3 \\
x - y + z = 1
\end{cases}
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

---

### Solution

#### Step 1. Solve the Linear System to Find a Parametric Equation and First Direction Vector

Consider the system of two plane equations in three variables:

$$
\begin{cases}
x + y + z = 3 & \quad (1) \\
x - y + z = 1 & \quad (2)
\end{cases}
$$

1. **Eliminate $y$ to solve for $x$ and $z$:**
   Add equation $(1)$ and equation $(2)$:
   $$
   \begin{aligned}
   (x + y + z) + (x - y + z) &= 3 + 1 \\
   2x + 2z &= 4 \\
   x + z &= 2 \\
   x &= 2 - z
   \end{aligned}
   $$

2. **Eliminate $x$ and $z$ to solve for $y$:**
   Subtract equation $(2)$ from equation $(1)$:
   $$
   \begin{aligned}
   (x + y + z) - (x - y + z) &= 3 - 1 \\
   2y &= 2 \\
   y &= 1
   \end{aligned}
   $$

3. **Introduce a Free Parameter $t \in \mathbb{R}$:**
   Let $z = t$ (where $t \in \mathbb{R}$). Substituting $z = t$ into the expressions above gives the **parametric equations** of the line of intersection:
   $$
   \begin{cases}
   x = 2 - t \\
   y = 1 \\
   z = t
   \end{cases}
   \qquad (t \in \mathbb{R})
   $$

   In vector form, the line is:
   $$
   (x, y, z) = (2, 1, 0) + t(-1, 0, 1)
   $$

4. **Method 1 — Direction Vector from the System of Equations:**
   Reading the coefficients of the parameter $t$ directly from the parametric form gives the first direction vector:
   $$
   \mathbf{v}_1 = \begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix}
   $$

---

#### Step 2. Method 2 — Direction Vector from the Cross Product of Normal Vectors

Because the line of intersection lies inside **both** planes simultaneously, its direction vector must be perpendicular to the normal vector of the first plane **and** perpendicular to the normal vector of the second plane.

1. **Read the Normal Vectors from the Plane Equations:**
   - Plane 1 ($x + y + z = 3$):
     $$
     \mathbf{n}_1 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
     $$
   - Plane 2 ($x - y + z = 1$):
     $$
     \mathbf{n}_2 = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}
     $$

2. **Compute the Cross Product $\mathbf{v}_2 = \mathbf{n}_1 \times \mathbf{n}_2$:**
   $$
   \begin{aligned}
   \mathbf{v}_2
   &= \mathbf{n}_1 \times \mathbf{n}_2 \\[6pt]
   &= \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix} \times \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   (1)(1) - (1)(-1) \\
   (1)(1) - (1)(1) \\
   (1)(-1) - (1)(1)
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   1 + 1 \\
   1 - 1 \\
   -1 - 1
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 2 \\ 0 \\ -2 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 3. Compare the Two Direction Vectors

Compare $\mathbf{v}_1 = (-1, 0, 1)^T$ (from solving the system) and $\mathbf{v}_2 = (2, 0, -2)^T$ (from the cross product):

$$
\mathbf{v}_2 = \begin{pmatrix} 2 \\ 0 \\ -2 \end{pmatrix} = -2 \begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix} = -2\mathbf{v}_1
$$

- **Collinearity (Parallelism):** Both vectors are nonzero scalar multiples of each other ($\mathbf{v}_2 = -2\mathbf{v}_1$), so they are **parallel** and span the exact same 1-dimensional direction subspace in $\mathbb{R}^3$.
- **Difference in Scale and Orientation:** $\mathbf{v}_2$ has twice the magnitude of $\mathbf{v}_1$ ($|\mathbf{v}_2| = \sqrt{8} = 2\sqrt{2}$ vs. $|\mathbf{v}_1| = \sqrt{2}$) and points in the opposite orientation along the line (due to the negative scalar factor $-2$).
- **Geometric Equivalence:** Because a line's direction vector is only determined up to a nonzero scalar multiple, using either $\mathbf{v}_1 = (-1, 0, 1)^T$ or $\mathbf{v}_2 = (2, 0, -2)^T$ with the point $(2, 1, 0)$ generates the **exact same geometric line**.
