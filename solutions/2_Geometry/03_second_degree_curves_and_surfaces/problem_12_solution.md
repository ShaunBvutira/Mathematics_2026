### Exercise 12. Recognizing a Surface from Cross-Sections

#### Question

A certain surface has the following properties:

- the cross-section $z = 0$ is a point,
- for $z > 0$, the cross-sections $z = \text{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

---

### Solution

#### Step 1. Proposed Equation

The simplest equation for a surface with all three properties is the standard **circular paraboloid** opening upward along the positive $z$-axis:

$$z = x^2 + y^2$$

*(More generally, any scaled circular paraboloid $z = a(x^2 + y^2)$ with constant $a > 0$ also satisfies every condition.)*

---

#### Step 2. Justification of Each Property

Verify that $z = x^2 + y^2$ satisfies each of the three given geometric properties:

1. **The cross-section $z = 0$ is a single point:**
   Substitute $z = 0$ into $z = x^2 + y^2$:
   $$x^2 + y^2 = 0$$
   Because $x^2 \ge 0$ and $y^2 \ge 0$ for all real $x, y \in \mathbb{R}$, their sum equals $0$ if and only if $x = 0$ and $y = 0$. Therefore, the cross-section in the plane $z = 0$ consists solely of the origin:
   $$(0, 0, 0)$$
   *(Moreover, for $z < 0$, $x^2 + y^2 = z < 0$ has no real solutions, so the surface lies entirely in the half-space $z \ge 0$ with vertex at $(0, 0, 0)$.)*

2. **For $z > 0$, the horizontal cross-sections $z = c$ are circles with increasing radius:**
   Intersect the surface with a horizontal plane $z = c$ where $c > 0$:
   $$x^2 + y^2 = c$$
   This is the equation of a circle in the plane $z = c$ centered on the $z$-axis at $(0, 0, c)$ with radius
   $$r(c) = \sqrt{c}.$$
   Because the function $r(c) = \sqrt{c}$ is strictly increasing for all $c > 0$ (e.g., $r(1) = 1$, $r(4) = 2$, $r(9) = 3$), the circular cross-sections grow wider as $z$ increases.

3. **Vertical cross-sections through the $Oz$ axis are parabolas:**
   Any vertical plane containing the $Oz$ axis is determined by a horizontal direction angle $\theta \in [0, 2\pi)$ and has parametric/cylindrical description $x = s\cos\theta$, $y = s\sin\theta$ (where $s \in \mathbb{R}$ is the signed radial distance from the $Oz$ axis). Substituting into $z = x^2 + y^2$ gives:
   $$\begin{aligned} z &= (s\cos\theta)^2 + (s\sin\theta)^2 \\ &= s^2(\cos^2\theta + \sin^2\theta) \\ &= s^2 \end{aligned}$$
   In every vertical plane through the $Oz$ axis—for example:
   - the $xz$-plane ($y = 0$): $z = x^2$,
   - the $yz$-plane ($x = 0$): $z = y^2$—

   the cross-section is a standard upward-opening **parabola** with vertex at $(0, 0, 0)$.

---

#### Step 3. Sketch of the Surface $z = x^2 + y^2$

```text
                    z
                    ^
              . - - | - - .
            (_______|_______)   z = 4  (circle of radius r = 2)
             \      |      /
              \ . - | - . /
               (____|____)      z = 1  (circle of radius r = 1)
                \   |   /
                 '. | .'
    ---------------+*+---------------> x, y
                 (0,0,0)        z = 0  (single point / vertex)
