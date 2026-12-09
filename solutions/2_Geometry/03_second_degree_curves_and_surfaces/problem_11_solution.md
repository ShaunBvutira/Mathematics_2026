### Exercise 11. Two Similar Surfaces

#### Question

Compare

$$x^2 + y^2 - z^2 = 1$$

and

$$x^2 + y^2 - z^2 = -1.$$

For several values $z = c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

---

### Solution

#### Step 1. Analyze Horizontal Cross-Sections ($z = c$) for Both Surfaces

Intersect each surface with a horizontal plane $z = c$ ($c \in \mathbb{R}$) by substituting $z = c$ and solving for $x^2 + y^2$:

1. **Surface $S_1 : x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet):**
   Setting $z = c$ gives:
   $$x^2 + y^2 = 1 + c^2$$
   Because $c^2 \ge 0$ for every real number $c$, the right-hand side satisfies $1 + c^2 \ge 1 > 0$ **for all $c \in \mathbb{R}$**.
   - **Existence:** Every horizontal plane $z = c$ intersects $S_1$.
   - **Shape and radius:** The cross-section is always a circle centered on the $z$-axis at $(0, 0, c)$ with radius
     $$r_1(c) = \sqrt{1 + c^2}.$$
   - **Minimum radius (waist):** At $c = 0$, $r_1(0) = \sqrt{1} = 1$ (the narrowest circle, called the **throat** or **waist**). As $\vert{}c\vert{}$ increases, $r_1(c)$ grows strictly and without bound ($r_1(c) \approx \vert{}c\vert{}$ for large $\vert{}c\vert{}$).

2. **Surface $S_2 : x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets):**
   Setting $z = c$ gives:
   $$x^2 + y^2 = c^2 - 1$$
   Since $x^2 + y^2 \ge 0$ for all real $(x, y)$, a real cross-section exists **if and only if** $c^2 - 1 \ge 0$, i.e., $\vert{}c\vert{} \ge 1$ ($c \le -1$ or $c \ge 1$).
   - **For $\vert{}c\vert{} < 1$ (i.e., $-1 < c < 1$):** $c^2 - 1 < 0$, so there is **no real cross-section** (the region between $z = -1$ and $z = 1$ is completely empty).
   - **For $c = \pm 1$:** $x^2 + y^2 = 0$, so the cross-section degenerates to a **single point** (radius $r_2(\pm 1) = 0$), giving the two **vertices** $(0, 0, 1)$ and $(0, 0, -1)$.
   - **For $\vert{}c\vert{} > 1$:** $c^2 - 1 > 0$, so the cross-section is a circle centered at $(0, 0, c)$ with radius
     $$r_2(c) = \sqrt{c^2 - 1}.$$

---

#### Step 2. Comparison Table of Cross-Sections at Sample Values $z = c$

| Plane $z = c$ | $S_1 : x^2 + y^2 - z^2 = 1$ ($x^2 + y^2 = 1 + c^2$) | $S_2 : x^2 + y^2 - z^2 = -1$ ($x^2 + y^2 = c^2 - 1$) |
| :--- | :--- | :--- |
| **$c = 0$** | Circle of radius $r_1 = \sqrt{1} = 1$ (narrowest waist) | **No cross-section** ($x^2 + y^2 = -1 < 0$) |
| **$c = \pm \frac{1}{2}$** | Circle of radius $r_1 = \sqrt{\frac{5}{4}} = \frac{\sqrt{5}}{2} \approx 1.12$ | **No cross-section** ($x^2 + y^2 = -\frac{3}{4} < 0$) |
| **$c = \pm 1$** | Circle of radius $r_1 = \sqrt{2} \approx 1.41$ | **Single point** $(0, 0, \pm 1)$, radius $r_2 = 0$ (vertices) |
| **$c = \pm 2$** | Circle of radius $r_1 = \sqrt{5} \approx 2.24$ | Circle of radius $r_2 = \sqrt{3} \approx 1.73$ |
| **$c = \pm 3$** | Circle of radius $r_1 = \sqrt{10} \approx 3.16$ | Circle of radius $r_2 = \sqrt{8} = 2\sqrt{2} \approx 2.83$ |

---

#### Step 3. Qualitative Differences Between the Two Surfaces

1. **Connectivity (One Piece vs. Two Separate Pieces):**
   - $S_1 : x^2 + y^2 - z^2 = 1$ is a **hyperboloid of one sheet**: because every horizontal plane $z = c$ produces a circle of radius at least $1$, the surface forms a **single connected, continuous hollow tube** extending infinitely upward and downward along the $z$-axis.
   - $S_2 : x^2 + y^2 - z^2 = -1$ is a **hyperboloid of two sheets**: because the slab $-1 < z < 1$ contains no points of the surface, $S_2$ splits into **two disconnected bowl-shaped sheets**—an upper sheet in $z \ge 1$ with vertex $(0, 0, 1)$, and a lower sheet in $z \le -1$ with vertex $(0, 0, -1)$.

2. **Vertical Profiles (Meridian Cross-Sections, e.g., $y = 0$):**
   - On $S_1$, setting $y = 0$ yields $x^2 - z^2 = 1$, a hyperbola opening **horizontally** (left and right) with vertices $(\pm 1, 0, 0)$. Rotating this hyperbola around the $z$-axis sweeps out the single-sheeted waist.
   - On $S_2$, setting $y = 0$ yields $z^2 - x^2 = 1$, a hyperbola opening **vertically** (upward and downward) with vertices $(0, 0, \pm 1)$. Rotating this hyperbola around the $z$-axis sweeps out the two separate cups.

3. **Shared Asymptotic Cone ($x^2 + y^2 - z^2 = 0$):**
   - For very large $\vert{}c\vert{}$, both radii satisfy $r_1(c) = \sqrt{c^2 + 1} > \vert{}c\vert{}$ and $r_2(c) = \sqrt{c^2 - 1} < \vert{}c\vert{}$, with both approaching $\vert{}c\vert{}$ as $\vert{}c\vert{} \to \infty$. Geometrically, $S_1$ hugs the double cone $x^2 + y^2 = z^2$ from the **outside**, whereas $S_2$ nests inside the upper and lower nappes of the exact same cone from the **inside**.

---

#### Step 4. Sketches of Both Surfaces

```text
  S_1: x^2 + y^2 - z^2 = 1                 S_2: x^2 + y^2 - z^2 = -1
  (Hyperboloid of One Sheet)               (Hyperboloid of Two Sheets)

              z                                        z
              ^                                        ^
        . - - | - - .                            . - - | - - .
      (_______|_______)  z = 2                 (_______|_______)  z = 2
       \      |      /                          \      |      /
        \  .--|--.  /                            '.    |    .'
  -------(+---+---+)-------> x, y                  ' - * - '      Vertex (0,0,1)
        /  '--|--'  \  Waist r = 1                     |
       /      |      \  at z = 0        ---------------+---------------> x, y
      (_______|_______)                                |   (Empty gap: -1 < z < 1)
        ' - - | - - '    z = -2                  . - * - .      Vertex (0,0,-1)
              |                                 .'     |     '.
                                               /       |       \
                                              (________|________) z = -2
                                               ' - - - | - - - '
