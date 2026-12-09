### Exercise 15. Complete Classification of a Line Relative to a Plane

#### Question

Let

$$
L : \mathbf{p} + t\mathbf{v}, \qquad \Pi : \mathbf{n} \cdot \mathbf{x} = d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

---

### Solution

#### Step 1. Algebraic Derivation of the Classification Criteria

Assume $\mathbf{v} \neq \mathbf{0}$ (so $L$ is a genuine line) and $\mathbf{n} \neq \mathbf{0}$ (so $\Pi$ is a genuine plane). To find all points common to $L$ and $\Pi$, substitute the general point $\mathbf{x}(t) = \mathbf{p} + t\mathbf{v}$ of the line into the plane equation $\mathbf{n} \cdot \mathbf{x} = d$:

$$
\begin{aligned}
\mathbf{n} \cdot (\mathbf{p} + t\mathbf{v}) &= d \\
\mathbf{n} \cdot \mathbf{p} + t(\mathbf{n} \cdot \mathbf{v}) &= d \\
(\mathbf{n} \cdot \mathbf{v})\,t &= d - \mathbf{n} \cdot \mathbf{p}
\end{aligned}
$$

This is a single linear equation $A t = B$ in the scalar parameter $t \in \mathbb{R}$, where $A = \mathbf{n} \cdot \mathbf{v}$ and $B = d - \mathbf{n} \cdot \mathbf{p}$. The number of solutions $t$ completely determines the geometric relationship between $L$ and $\Pi$:

1. **Case 1 — One Intersection Point (Transverse Intersection):**
   - **Condition:**
     $$
     \mathbf{n} \cdot \mathbf{v} \neq 0
     $$
   - **Geometric & algebraic meaning:** The direction vector $\mathbf{v}$ is **not perpendicular** to the plane's normal vector $\mathbf{n}$, so the line cuts across the plane at a nonzero angle. The equation $(\mathbf{n} \cdot \mathbf{v})\,t = d - \mathbf{n} \cdot \mathbf{p}$ has a **unique solution**:
     $$
     t^* = \frac{d - \mathbf{n} \cdot \mathbf{p}}{\mathbf{n} \cdot \mathbf{v}}
     $$
     yielding the unique intersection point $\mathbf{x}^* = \mathbf{p} + t^*\mathbf{v}$.

2. **Case 2 — Strictly Parallel with No Common Points ($L \parallel \Pi,\; L \cap \Pi = \emptyset$):**
   - **Condition:**
     $$
     \mathbf{n} \cdot \mathbf{v} = 0 \qquad \text{and} \qquad \mathbf{n} \cdot \mathbf{p} \neq d
     $$
   - **Geometric & algebraic meaning:** Because $\mathbf{n} \cdot \mathbf{v} = 0$, the direction vector $\mathbf{v}$ is **perpendicular** to $\mathbf{n}$ (hence parallel to $\Pi$), while $\mathbf{n} \cdot \mathbf{p} \neq d$ means the base point $\mathbf{p}$ does **not** lie on $\Pi$. The parameter equation reduces to $0 \cdot t = d - \mathbf{n} \cdot \mathbf{p} \neq 0$, which is **inconsistent (no solution)**, so the line stays at a constant nonzero distance from the plane and never meets it.

3. **Case 3 — Line Contained in the Plane ($L \subset \Pi$, Infinitely Many Common Points):**
   - **Condition:**
     $$
     \mathbf{n} \cdot \mathbf{v} = 0 \qquad \text{and} \qquad \mathbf{n} \cdot \mathbf{p} = d
     $$
   - **Geometric & algebraic meaning:** The direction vector $\mathbf{v}$ is parallel to the plane ($\mathbf{n} \cdot \mathbf{v} = 0$) **and** the base point $\mathbf{p}$ lies directly on the plane ($\mathbf{n} \cdot \mathbf{p} = d$). The parameter equation becomes $0 \cdot t = 0$, which is an **identity satisfied for every $t \in \mathbb{R}$**, meaning the entire line lies inside $\Pi$.

---

#### Step 2. Summary Classification Table

| Case | Condition on $\mathbf{n} \cdot \mathbf{v}$ | Condition on $\mathbf{n} \cdot \mathbf{p}$ | Parameter Equation $(\mathbf{n} \cdot \mathbf{v})t = d - \mathbf{n} \cdot \mathbf{p}$ | Geometric Relation |
| :--- | :--- | :--- | :--- | :--- |
| **1. Single intersection** | $\mathbf{n} \cdot \mathbf{v} \neq 0$ | Any real value | Unique $t = \dfrac{d - \mathbf{n} \cdot \mathbf{p}}{\mathbf{n} \cdot \mathbf{v}}$ | $L$ pierces $\Pi$ at **one point** |
| **2. Strictly parallel** | $\mathbf{n} \cdot \mathbf{v} = 0$ | $\mathbf{n} \cdot \mathbf{p} \neq d$ | $0 \cdot t = \text{nonzero}$ (no solution) | $L \parallel \Pi$ with **no common points** |
| **3. Line in plane** | $\mathbf{n} \cdot \mathbf{v} = 0$ | $\mathbf{n} \cdot \mathbf{p} = d$ | $0 \cdot t = 0$ (all $t \in \mathbb{R}$) | **Entire line $L$ lies inside $\Pi$** |

---

#### Step 3. Numerical Illustrations Using a Fixed Plane $\Pi$

Fix the plane $\Pi : x + y + z = 3$, which has normal vector $\mathbf{n} = (1, 1, 1)$ and constant $d = 3$:

1. **Example of Case 1 (One Intersection Point):**
   Let $L_1 : (x, y, z) = (0, 0, 0) + t(1, 1, 1)$, so $\mathbf{p} = (0, 0, 0)$ and $\mathbf{v} = (1, 1, 1)$.
   - **Check condition:**
     $$
     \mathbf{n} \cdot \mathbf{v} = (1, 1, 1) \cdot (1, 1, 1) = 1 + 1 + 1 = 3 \neq 0
     $$
   - **Find the intersection point:**
     $$
     t^* = \frac{d - \mathbf{n} \cdot \mathbf{p}}{\mathbf{n} \cdot \mathbf{v}} = \frac{3 - 0}{3} = 1 \implies \mathbf{x}^* = (0, 0, 0) + 1(1, 1, 1) = (1, 1, 1)
     $$
     Line $L_1$ intersects $\Pi$ at the single point $(1, 1, 1)$.

2. **Example of Case 2 (Strictly Parallel with No Common Points):**
   Let $L_2 : (x, y, z) = (0, 0, 0) + t(1, -1, 0)$, so $\mathbf{p} = (0, 0, 0)$ and $\mathbf{v} = (1, -1, 0)$.
   - **Check conditions:**
     $$
     \begin{aligned}
     \mathbf{n} \cdot \mathbf{v} &= (1, 1, 1) \cdot (1, -1, 0) = 1 - 1 + 0 = 0 \\
     \mathbf{n} \cdot \mathbf{p} &= (1, 1, 1) \cdot (0, 0, 0) = 0 \neq 3 = d
     \end{aligned}
     $$
   - **Result:** Substituting $\mathbf{x}(t) = (t, -t, 0)$ into $x + y + z = 3$ gives $t + (-t) + 0 = 0 \neq 3$ for all $t \in \mathbb{R}$. Thus, $L_2$ is strictly parallel to $\Pi$ (lying in the parallel plane $x + y + z = 0$) and has **no common points** with $\Pi$.

3. **Example of Case 3 (Line Contained in the Plane):**
   Let $L_3 : (x, y, z) = (1, 1, 1) + t(1, -1, 0)$, so $\mathbf{p} = (1, 1, 1)$ and $\mathbf{v} = (1, -1, 0)$.
   - **Check conditions:**
     $$
     \begin{aligned}
     \mathbf{n} \cdot \mathbf{v} &= (1, 1, 1) \cdot (1, -1, 0) = 1 - 1 + 0 = 0 \\
     \mathbf{n} \cdot \mathbf{p} &= (1, 1, 1) \cdot (1, 1, 1) = 1 + 1 + 1 = 3 = d
     \end{aligned}
     $$
   - **Result:** Substituting $\mathbf{x}(t) = (1 + t,\; 1 - t,\; 1)$ into $x + y + z = 3$ gives $(1 + t) + (1 - t) + 1 = 3$ identically for every $t \in \mathbb{R}$. Hence, the **entire line $L_3$ lies inside $\Pi$**.
