### Exercise 13. Closest Point on a Plane

#### Question

Find the point on the plane $x + 2y + 2z = 4$ closest to $P = (3, 0, 0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

---

### Solution

#### Step 1. Set Up the Normal Line Through $P$

The closest point $Q$ on a plane to an external point $P$ is the orthogonal projection of $P$ onto the plane—that is, the intersection of the plane with the line passing through $P$ in the direction of the plane's normal vector $\mathbf{n}$.

1. **Normal vector to the plane $x + 2y + 2z = 4$:**
   Reading the coefficients of $x$, $y$, and $z$ gives:
   $$
   \mathbf{n} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}
   $$

2. **Parametric equations of the line through $P = (3, 0, 0)$ parallel to $\mathbf{n}$:**
   $$
   \begin{cases}
   x = 3 + t \\
   y = 0 + 2t = 2t \\
   z = 0 + 2t = 2t
   \end{cases}
   \qquad (t \in \mathbb{R})
   $$

---

#### Step 2. Find the Intersection Point $Q$ (Closest Point on the Plane)

Substitute the parametric expressions $x = 3 + t$, $y = 2t$, and $z = 2t$ into the plane equation $x + 2y + 2z = 4$:

$$
\begin{aligned}
(3 + t) + 2(2t) + 2(2t) &= 4 \\
3 + t + 4t + 4t &= 4 \\
3 + 9t &= 4 \\
9t &= 1 \\
t &= \frac{1}{9}
\end{aligned}
$$

Substitute $t = \frac{1}{9}$ back into the parametric equations to obtain the coordinates of the closest point $Q$:

$$
\begin{aligned}
x &= 3 + \frac{1}{9} = \frac{28}{9} \\[6pt]
y &= 2\left(\frac{1}{9}\right) = \frac{2}{9} \\[6pt]
z &= 2\left(\frac{1}{9}\right) = \frac{2}{9}
\end{aligned}
$$

Thus, the closest point on the plane is:

$$
Q = \left(\frac{28}{9},\; \frac{2}{9},\; \frac{2}{9}\right)
$$

*(Quick check that $Q$ lies on the plane: $\frac{28}{9} + 2\left(\frac{2}{9}\right) + 2\left(\frac{2}{9}\right) = \frac{28 + 4 + 4}{9} = \frac{36}{9} = 4$.)*

---

#### Step 3. Compute the Distance Between $P$ and $Q$

1. **Displacement vector $\overrightarrow{PQ}$:**
   $$
   \overrightarrow{PQ} = Q - P = \begin{pmatrix} \dfrac{28}{9} - 3 \\[6pt] \dfrac{2}{9} - 0 \\[6pt] \dfrac{2}{9} - 0 \end{pmatrix} = \begin{pmatrix} \dfrac{1}{9} \\[6pt] \dfrac{2}{9} \\[6pt] \dfrac{2}{9} \end{pmatrix}
   $$

2. **Euclidean distance $d(P, Q) = \|\overrightarrow{PQ}\|$:**
   $$
   \begin{aligned}
   d(P, Q)
   &= \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2} \\
   &= \sqrt{\frac{1 + 4 + 4}{81}} \\
   &= \sqrt{\frac{9}{81}} \\
   &= \frac{3}{9} \\
   &= \frac{1}{3}
   \end{aligned}
   $$

*(Verification via the point-to-plane distance formula for $Ax + By + Cz + D = 0$, i.e., $x + 2y + 2z - 4 = 0$ at $P = (3, 0, 0)$:*
$$
d = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|-1|}{\sqrt{9}} = \frac{1}{3}
$$
*which matches identically.)*

---

#### Step 4. Check That the Segment $\overline{PQ}$ Is Perpendicular to the Plane

A line segment $\overline{PQ}$ is perpendicular to the plane if and only if its direction vector $\overrightarrow{PQ}$ is parallel to the plane's normal vector $\mathbf{n} = (1, 2, 2)^T$ (equivalently, $\overrightarrow{PQ}$ is orthogonal to every vector parallel to the plane):

$$
\overrightarrow{PQ} = \begin{pmatrix} \dfrac{1}{9} \\[6pt] \dfrac{2}{9} \\[6pt] \dfrac{2}{9} \end{pmatrix} = \frac{1}{9} \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix} = \frac{1}{9}\mathbf{n}
$$

Because $\overrightarrow{PQ}$ is a nonzero scalar multiple of the normal vector $\mathbf{n}$ (specifically $\overrightarrow{PQ} = \frac{1}{9}\mathbf{n}$), the segment joining $P = (3, 0, 0)$ and $Q = \left(\frac{28}{9}, \frac{2}{9}, \frac{2}{9}\right)$ is strictly **perpendicular to the plane** $x + 2y + 2z = 4$.
