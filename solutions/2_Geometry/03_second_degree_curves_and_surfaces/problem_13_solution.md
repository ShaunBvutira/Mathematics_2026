### Exercise 13. Intersection of a Sphere and a Plane

#### Question

Given the sphere

$$
x^2 + y^2 + z^2 = 25
$$

and the plane $z = 3$, find the equation of the intersection curve and its radius. Then describe what happens for $z = c$ depending on $c$.

---

### Solution

#### Step 1. Find the Equation and Radius of the Intersection Curve at $z = 3$

The given equation $x^2 + y^2 + z^2 = 25$ describes a sphere centered at the origin $(0, 0, 0)$ with radius $R = \sqrt{25} = 5$.

To find the intersection with the horizontal plane $z = 3$, substitute $z = 3$ into the sphere's equation:

$$
\begin{aligned}
x^2 + y^2 + 3^2 &= 25 \\
x^2 + y^2 + 9 &= 25 \\
x^2 + y^2 &= 16
\end{aligned}
$$

- **Equation of the intersection curve:**
  In 3D Cartesian space, the curve is defined by the pair of equations
  $$
  \begin{cases}
  x^2 + y^2 = 16 \\
  z = 3
  \end{cases}
  $$
  which is a **circle** lying in the horizontal plane $z = 3$ with center $(0, 0, 3)$.

- **Radius of the intersection circle:**
  Comparing $x^2 + y^2 = 16$ with $x^2 + y^2 = r^2$ gives:
  $$
  r = \sqrt{16} = 4
  $$
  *(Geometric check: A right triangle is formed by the sphere's center $(0, 0, 0)$, the circle's center $(0, 0, 3)$ at vertical distance $3$, and any point on the circle at distance $R = 5$ from the origin. By the Pythagorean theorem, $r = \sqrt{5^2 - 3^2} = \sqrt{25 - 9} = 4$.)*

---

#### Step 2. General Analysis of the Intersection with $z = c$ Depending on $c$

For an arbitrary horizontal plane $z = c$ ($c \in \mathbb{R}$), substituting $z = c$ into $x^2 + y^2 + z^2 = 25$ yields:

$$
x^2 + y^2 = 25 - c^2
$$

Because $x^2 + y^2 \ge 0$ for all real $(x, y)$, the nature of the intersection depends on the sign of $25 - c^2$ (i.e., comparing $|c|$ to the sphere's radius $R = 5$):

1. **Case 1: $|c| < 5$ (i.e., $-5 < c < 5$) — Circle of Radius $r(c) = \sqrt{25 - c^2}$**
   - Here $25 - c^2 > 0$, so the plane cuts strictly through the interior of the sphere.
   - The intersection is a **circle** in the plane $z = c$ centered at $(0, 0, c)$ with radius
     $$
     r(c) = \sqrt{25 - c^2}.
     $$
   - **Maximum circle (Great Circle):** At $c = 0$ (the equatorial plane $z = 0$), the radius reaches its maximum $r(0) = \sqrt{25} = 5$, equal to the radius of the sphere itself. As $|c|$ increases from $0$ toward $5$, the circle shrinks smoothly.

2. **Case 2: $|c| = 5$ (i.e., $c = 5$ or $c = -5$) — Single Tangent Point (Radius $r = 0$)**
   - Here $25 - c^2 = 0$, so the equation reduces to $x^2 + y^2 = 0$, whose unique real solution is $(x, y) = (0, 0)$.
   - The plane is **tangent** to the sphere at a **single point** (radius $r = 0$):
     - At $c = 5$: the north pole $(0, 0, 5)$.
     - At $c = -5$: the south pole $(0, 0, -5)$.

3. **Case 3: $|c| > 5$ (i.e., $c < -5$ or $c > 5$) — Empty Set (No Intersection)**
   - Here $25 - c^2 < 0$, so $x^2 + y^2 = 25 - c^2 < 0$ has **no real solutions** (a sum of squares of real numbers cannot be negative).
   - Geometrically, the plane lies completely above or below the sphere and does not intersect it ($\emptyset$).

---

#### Summary Table

| Range of $c$ | Value of $25 - c^2$ | Geometric Intersection with $x^2 + y^2 + z^2 = 25$ | Radius $r(c)$ |
| :--- | :--- | :--- | :--- |
| **$c = 0$** | $25 > 0$ | **Great circle** centered at $(0, 0, 0)$ | $r = 5$ (maximum) |
| **$0 < |c| < 5$** | $25 - c^2 > 0$ | **Circle** centered at $(0, 0, c)$ | $r = \sqrt{25 - c^2}$ |
| **$c = \pm 5$** | $0$ | **Single tangent point** $(0, 0, 5)$ or $(0, 0, -5)$ | $r = 0$ (degenerate) |
| **$|c| > 5$** | $25 - c^2 < 0$ | **Empty set ($\emptyset$)** — plane misses the sphere | Does not exist |
