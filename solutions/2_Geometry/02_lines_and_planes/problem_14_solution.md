### Exercise 14. Contrast: Intersection and Parallelism

#### Question

From the point $P = (0, 0, 1)$, two lines are drawn with direction vectors

$$
\mathbf{v}_1 = (2, 1, -1), \qquad \mathbf{v}_2 = (2, 1, 0).
$$

For each line, analyze its position relative to the plane $z = 0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

---

### Solution

#### Step 1. Write the Equations of Both Lines and Identify the Plane's Normal Vector

1. **Line $L_1$ (passing through $P = (0, 0, 1)$ with direction $\mathbf{v}_1 = (2, 1, -1)$):**
   $$
   \mathbf{r}_1(t) = (0, 0, 1) + t(2, 1, -1) = (2t,\; t,\; 1 - t) \qquad (t \in \mathbb{R})
   $$
   In parametric form:
   $$
   \begin{cases}
   x = 2t \\
   y = t \\
   z = 1 - t
   \end{cases}
   $$

2. **Line $L_2$ (passing through $P = (0, 0, 1)$ with direction $\mathbf{v}_2 = (2, 1, 0)$):**
   $$
   \mathbf{r}_2(s) = (0, 0, 1) + s(2, 1, 0) = (2s,\; s,\; 1) \qquad (s \in \mathbb{R})
   $$
   In parametric form:
   $$
   \begin{cases}
   x = 2s \\
   y = s \\
   z = 1
   \end{cases}
   $$

3. **Normal vector to the plane $\Pi : z = 0$ (the $xy$-plane):**
   Writing $z = 0$ as $0x + 0y + 1z = 0$ gives the unit normal vector pointing in the positive $z$-direction:
   $$
   \mathbf{n} = \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix}
   $$

---

#### Step 2. Analyze Line $L_1$ and Find Its Intersection Point with $z = 0$

1. **Position Relative to the Plane $z = 0$:**
   Compute the dot product of $\mathbf{v}_1$ with the plane's normal vector $\mathbf{n}$:
   $$
   \mathbf{v}_1 \cdot \mathbf{n} = \begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix} \cdot \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} = -1 \neq 0
   $$
   Because $\mathbf{v}_1 \cdot \mathbf{n} \neq 0$ (equivalently, the $z$-component of $\mathbf{v}_1$ is $-1 \neq 0$), $\mathbf{v}_1$ is **not orthogonal** to the normal vector $\mathbf{n}$. Therefore, line $L_1$ is **not parallel** to the plane $z = 0$ and **intersects the plane at a single unique point**.

2. **Find the Intersection Point:**
   Substitute the parametric $z$-coordinate $z = 1 - t$ of $L_1$ into the plane equation $z = 0$:
   $$
   1 - t = 0 \implies t = 1
   $$
   Substitute $t = 1$ back into the parametric equations of $L_1$:
   $$
   \begin{aligned}
   x &= 2(1) = 2 \\
   y &= 1 \\
   z &= 1 - 1 = 0
   \end{aligned}
   $$
   Thus, line $L_1$ intersects the plane $z = 0$ at the point:
   $$
   Q = (2, 1, 0)
   $$

---

#### Step 3. Analyze Line $L_2$ and Explain Parallelism Without Solving an Equation

1. **Position Relative to the Plane $z = 0$:**
   Line $L_2$ is **strictly parallel to the plane $z = 0$** (it lies at a constant height $1$ unit above the $xy$-plane and never intersects it).

2. **How to Recognize Parallelism Without Solving an Equation:**
   - **Zero $z$-component (constant height):** In $\mathbf{v}_2 = (2, 1, 0)$, the third component is $0$. Moving along $L_2$ changes $x$ and $y$ but produces **zero change in $z$** ($\Delta z = 0$). Since the line starts at $P = (0, 0, 1)$ where $z = 1 \neq 0$ and its height $z$ never changes, every point on $L_2$ stays permanently in the horizontal plane $z = 1$, strictly parallel to $z = 0$.
   - **Orthogonality to the normal vector ($\mathbf{v}_2 \cdot \mathbf{n} = 0$):** A line is parallel to a plane if and only if its direction vector is perpendicular to the plane's normal vector:
     $$
     \mathbf{v}_2 \cdot \mathbf{n} = \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix} \cdot \begin{pmatrix} 0 \\ 0 \\ 1 \end{pmatrix} = 2(0) + 1(0) + 0(1) = 0
     $$
     Because $\mathbf{v}_2 \perp \mathbf{n}$ and the starting point $P = (0, 0, 1)$ does not lie in $z = 0$ ($1 \neq 0$), $L_2$ is strictly parallel to $z = 0$ with zero intersection points.

---

#### Summary Comparison

| Line | Direction Vector $\mathbf{v}$ | Dot Product $\mathbf{v} \cdot \mathbf{n}$ | Relation to Plane $z = 0$ | Intersection Point |
| :--- | :--- | :--- | :--- | :--- |
| **$L_1$** | $(2, 1, -1)$ | $-1 \neq 0$ | **Intersects** transversely | $(2, 1, 0)$ (at $t = 1$) |
| **$L_2$** | $(2, 1, 0)$ | $0$ | **Strictly parallel** ($z = 1$ everywhere) | None ($\emptyset$) |
