### Exercise 11. Plane Containing a Line and a Point

#### Question

Find the equation of the plane containing

$$
(x, y, z) = (1, 0, 2) + t(1, 1, -1)
$$

and the point $P = (0, 2, 1)$. Check that both the entire line and the point lie in the plane you obtain.

---

### Solution

#### Step 1. Extract Two Non-Parallel Direction Vectors Lying in the Plane

To uniquely determine a plane in $\mathbb{R}^3$, we need a point in the plane and two linearly independent (non-parallel) direction vectors parallel to the plane:

1. **Point and direction vector from the given line:**
   From the parametric vector equation $(x, y, z) = (1, 0, 2) + t(1, 1, -1)$, the line passes through the point
   $$
   Q = (1, 0, 2)
   $$
   and has direction vector
   $$
   \mathbf{v} = \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix}.
   $$

2. **Verify that $P = (0, 2, 1)$ does not lie on the line:**
   If $P$ were on the line, there would exist a scalar $t \in \mathbb{R}$ such that $(1 + t,\; t,\; 2 - t) = (0, 2, 1)$. Comparing coordinates gives:
   - First coordinate: $1 + t = 0 \implies t = -1$
   - Second coordinate: $t = 2$

   Since $-1 \neq 2$, the point $P$ is not on the line, so the line and $P$ determine a **unique plane**.

3. **Second direction vector joining $Q$ to $P$:**
   Form the vector $\mathbf{u} = \overrightarrow{QP}$ from $Q = (1, 0, 2)$ to $P = (0, 2, 1)$:
   $$
   \mathbf{u} = \overrightarrow{QP} = P - Q = \begin{pmatrix} 0 - 1 \\ 2 - 0 \\ 1 - 2 \end{pmatrix} = \begin{pmatrix} -1 \\ 2 \\ -1 \end{pmatrix}
   $$

---

#### Step 2. Compute a Normal Vector $\mathbf{n}$ to the Plane

A normal vector $\mathbf{n}$ must be perpendicular to both $\mathbf{v}$ and $\mathbf{u}$. Compute the cross product $\mathbf{n} = \mathbf{v} \times \mathbf{u}$:

$$
\begin{aligned}
\mathbf{n}
&= \mathbf{v} \times \mathbf{u} \\[6pt]
&= \begin{pmatrix} 1 \\ 1 \\ -1 \end{pmatrix} \times \begin{pmatrix} -1 \\ 2 \\ -1 \end{pmatrix} \\[6pt]
&= \begin{pmatrix}
(1)(-1) - (-1)(2) \\
(-1)(-1) - (1)(-1) \\
(1)(2) - (1)(-1)
\end{pmatrix} \\[6pt]
&= \begin{pmatrix}
-1 + 2 \\
1 + 1 \\
2 + 1
\end{pmatrix} \\[6pt]
&= \begin{pmatrix} 1 \\ 2 \\ 3 \end{pmatrix}
\end{aligned}
$$

*(Quick orthogonality check: $\mathbf{n} \cdot \mathbf{v} = 1(1) + 2(1) + 3(-1) = 1 + 2 - 3 = 0$ and $\mathbf{n} \cdot \mathbf{u} = 1(-1) + 2(2) + 3(-1) = -1 + 4 - 3 = 0$.)*

---

#### Step 3. Write the Equation of the Plane

Using the normal vector $\mathbf{n} = (1, 2, 3)$ and the point $Q = (1, 0, 2)$ in the point-normal form $n_x(x - x_0) + n_y(y - y_0) + n_z(z - z_0) = 0$:

$$
\begin{aligned}
1(x - 1) + 2(y - 0) + 3(z - 2) &= 0 \\
x - 1 + 2y + 3z - 6 &= 0 \\
x + 2y + 3z - 7 &= 0
\end{aligned}
$$

Thus, the Cartesian equation of the plane is:

$$
x + 2y + 3z = 7
$$

---

#### Step 4. Check That Both the Point $P$ and the Entire Line Lie in the Plane

1. **Check the point $P = (0, 2, 1)$:**
   Substitute $(x, y, z) = (0, 2, 1)$ into the left-hand side of $x + 2y + 3z = 7$:

   $$
   0 + 2(2) + 3(1) = 0 + 4 + 3 = 7
   $$

   The equation holds identically, confirming that $P = (0, 2, 1)$ lies in the plane.

2. **Check the entire line $(x, y, z) = (1 + t,\; t,\; 2 - t)$ for every $t \in \mathbb{R}$:**
   Substitute the general parametric point $(x(t), y(t), z(t)) = (1 + t,\; t,\; 2 - t)$ into the left-hand side of $x + 2y + 3z = 7$:

   $$
   \begin{aligned}
   x(t) + 2y(t) + 3z(t)
   &= (1 + t) + 2(t) + 3(2 - t) \\
   &= 1 + t + 2t + 6 - 3t \\
   &= (1 + 6) + (1 + 2 - 3)t \\
   &= 7 + 0 \cdot t \\
   &= 7
   \end{aligned}
   $$

   Because the parameter $t$ cancels out completely and the expression equals $7$ **for every $t \in \mathbb{R}$**, every single point on the line satisfies the plane equation—proving that the entire line lies in the plane $x + 2y + 3z = 7$.
