### Exercise 14. Cone and Cylinder

#### Question

Compare

$$x^2 + y^2 = z^2$$

and

$$x^2 + y^2 = 4.$$

For each surface, describe the cross-sections $z = c$, $x = 0$, and $y = 0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

---

### Solution

#### Step 1. Analyze Surface 1: $x^2 + y^2 = z^2$ (Right Circular Double Cone)

1. **Horizontal Cross-Sections ($z = c$, $c \in \mathbb{R}$):**
   Substitute $z = c$ into $x^2 + y^2 = z^2$:
   $$x^2 + y^2 = c^2$$
   - **For $c \neq 0$:** The cross-section is a **circle** in the plane $z = c$ centered on the $z$-axis at $(0, 0, c)$ with radius
     $$r_1(c) = \sqrt{c^2} = \vert{}c\vert{}.$$
     As $\vert{}c\vert{}$ increases, the circle expands linearly in both the upper ($z > 0$) and lower ($z < 0$) halves.
   - **For $c = 0$:** The equation becomes $x^2 + y^2 = 0$, which reduces to the **single point** $(0, 0, 0)$ (the vertex/apex of the cone, radius $r_1(0) = 0$).

2. **Vertical Cross-Section in the $yz$-Plane ($x = 0$):**
   Substitute $x = 0$ into $x^2 + y^2 = z^2$:
   $$y^2 = z^2 \implies z = \pm y$$
   The cross-section consists of **two intersecting straight lines** ($z = y$ and $z = -y$) meeting at a $90^\circ$ angle at the origin $(0, 0, 0)$.

3. **Vertical Cross-Section in the $xz$-Plane ($y = 0$):**
   Substitute $y = 0$ into $x^2 + y^2 = z^2$:
   $$x^2 = z^2 \implies z = \pm x$$
   The cross-section is again **two intersecting straight lines** ($z = x$ and $z = -x$) meeting at $(0, 0, 0)$.

---

#### Step 2. Analyze Surface 2: $x^2 + y^2 = 4$ (Right Circular Cylinder)

1. **Horizontal Cross-Sections ($z = c$, $c \in \mathbb{R}$):**
   Because $z$ does not appear in $x^2 + y^2 = 4$, setting $z = c$ leaves the equation unchanged:
   $$x^2 + y^2 = 4 \quad \text{in the plane } z = c$$
   - **For every $c \in \mathbb{R}$:** The cross-section is a **circle** centered at $(0, 0, c)$ with a **constant radius**
     $$r_2(c) = \sqrt{4} = 2.$$

2. **Vertical Cross-Section in the $yz$-Plane ($x = 0$):**
   Substitute $x = 0$ into $x^2 + y^2 = 4$:
   $$y^2 = 4 \implies y = \pm 2 \quad (z \in \mathbb{R})$$
   The cross-section consists of **two parallel vertical straight lines** ($y = 2$ and $y = -2$) in the $yz$-plane running parallel to the $z$-axis at distance $2$ on either side.

3. **Vertical Cross-Section in the $xz$-Plane ($y = 0$):**
   Substitute $y = 0$ into $x^2 + y^2 = 4$:
   $$x^2 = 4 \implies x = \pm 2 \quad (z \in \mathbb{R})$$
   The cross-section consists of **two parallel vertical straight lines** ($x = 2$ and $x = -2$) in the $xz$-plane running parallel to the $z$-axis.

---

#### Step 3. Summary Comparison Table

| Feature / Cross-Section | Surface 1: $x^2 + y^2 = z^2$ | Surface 2: $x^2 + y^2 = 4$ |
| :--- | :--- | :--- |
| **Surface Type** | **Right circular double cone** | **Right circular cylinder** |
| **Plane $z = c$ ($c \neq 0$)** | Circle of radius $r = \vert{}c\vert{}$ centered at $(0, 0, c)$ | Circle of constant radius $r = 2$ centered at $(0, 0, c)$ |
| **Plane $z = 0$** | Single point $(0, 0, 0)$ (apex / vertex) | Circle of radius $r = 2$ centered at $(0, 0, 0)$ |
| **Plane $x = 0$ ($yz$-plane)** | Two intersecting lines: $z = y$ and $z = -y$ | Two parallel vertical lines: $y = 2$ and $y = -2$ |
| **Plane $y = 0$ ($xz$-plane)** | Two intersecting lines: $z = x$ and $z = -x$ | Two parallel vertical lines: $x = 2$ and $x = -2$ |

---

#### Step 4. Sketches of Both Surfaces

```text
  Surface 1: x^2 + y^2 = z^2               Surface 2: x^2 + y^2 = 4
  (Double Cone, r(z) = |z|)                (Cylinder, constant r = 2)

              z                                        z
              ^                                        ^
        . - - | - - .                            . - - | - - .
      (_______|_______)  z = 2 (r = 2)         (_______|_______)  z = 2 (r = 2)
       \      |      /                          |      |      |
        \ . - | - . /                           |      |      |
         (____|____)     z = 1 (r = 1)          |      |      |
          \   |   /                             | . - -|- - . |
  ---------'- * -'---------> x, y        -------+(_____|_____)+-------> x, y
          / (0,0,0) \                           |      |  r=2 |   z = 0 (r = 2)
         .----|----.                            |      |      |
        (_____|_____)    z = -1 (r = 1)         |      |      |
       /      |      \                          | . - -|- - . |
      (_______|_______)  z = -2 (r = 2)         (______|______)   z = -2 (r = 2)
        ' - - | - - '                            ' - - | - - '
              |                                        |
