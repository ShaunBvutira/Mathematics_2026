### Exercise 15. Recognition and Sketch Without a Given Name

#### Question

Consider the two equations:

$$4x^2 + 9y^2 - 8x + 36y + 4 = 0,$$

$$4x^2 + y^2 = z^2.$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z = c$ and the cross-sections by the planes $x = 0$ and $y = 0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

---

### Part 1. First Equation: $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### Step 1. Reduce to Canonical Form by Completing the Square

Group the $x$-terms and $y$-terms separately and move the constant term to the right-hand side:

$$\begin{aligned} (4x^2 - 8x) + (9y^2 + 36y) &= -4 \\ 4(x^2 - 2x) + 9(y^2 + 4y) &= -4 \end{aligned}$$

Complete the square inside each parenthesis ($x^2 - 2x = (x - 1)^2 - 1$ and $y^2 + 4y = (y + 2)^2 - 4$):

$$\begin{aligned} 4\bigl[(x - 1)^2 - 1\bigr] + 9\bigl[(y + 2)^2 - 4\bigr] &= -4 \\ 4(x - 1)^2 - 4 + 9(y + 2)^2 - 36 &= -4 \\ 4(x - 1)^2 + 9(y + 2)^2 - 40 &= -4 \\ 4(x - 1)^2 + 9(y + 2)^2 &= 36 \end{aligned}$$

Divide both sides by $36$ to obtain the **canonical (standard) form**:

$$\begin{aligned} \frac{4(x - 1)^2}{36} + \frac{9(y + 2)^2}{36} &= 1 \\ \frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} &= 1 \\ \frac{(x - 1)^2}{3^2} + \frac{(y + 2)^2}{2^2} &= 1 \end{aligned}$$

---

#### Step 2. Recognize the Curve and Give Its Most Important Features

- **Curve Type:** A horizontal **ellipse** shifted to center $(1, -2)$ (stretched more along the horizontal direction since $a = 3 > b = 2$).
- **Center:**
  $$C = (1, -2)$$
- **Semiaxis Lengths:**
  - Horizontal semi-major axis: $a = \sqrt{9} = 3$ (total horizontal width $2a = 6$).
  - Vertical semi-minor axis: $b = \sqrt{4} = 2$ (total vertical height $2b = 4$).
- **Vertices (Endpoints of the Major Axis, $(h \pm a, k)$):**
  $$(1 - 3, -2) = (-2, -2) \qquad \text{and} \qquad (1 + 3, -2) = (4, -2)$$
- **Co-vertices (Endpoints of the Minor Axis, $(h, k \pm b)$):**
  $$(1, -2 - 2) = (1, -4) \qquad \text{and} \qquad (1, -2 + 2) = (1, 0)$$
- **Foci and Eccentricity:**
  Using $c^2 = a^2 - b^2 = 9 - 4 = 5 \implies c = \sqrt{5} \approx 2.24$:
  - **Foci:** $(1 \pm \sqrt{5},\; -2)$
  - **Eccentricity:** $e = \dfrac{c}{a} = \dfrac{\sqrt{5}}{3} \approx 0.75$

---

#### Step 3. Sketch of the Shifted Ellipse

```text
                    y
                    ^
                    |   * (1, 0) [Co-vertex / y-intercept]
  --+----+----+----+----+----+----+----+----+----> x
   -2   -1    0    1    2    3    4    5
              |  .'   '.
              | /       \
   -2 *-------+-* (1,-2)-+-------* (4, -2) [Vertex]
   (-2, -2)   | \       /
   [Vertex]   |  '.   .'
              |   * (1, -4) [Co-vertex]
              |
