### Problem 11. Volume of a Solid of Revolution

#### Question

The region under the graph

$$y = \sqrt{x}, \qquad x \in [0, 4],$$

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

---

### Solution

#### Step 1. Construct the Volume Integral Using the Disk Method

When the region bounded by $y = \sqrt{x}$, the $x$-axis ($y = 0$), and the vertical lines $x = 0$ and $x = 4$ is revolved around the $x$-axis, it forms a solid paraboloid opening to the right from the vertex at $(0, 0)$ to a circular base of radius $R = \sqrt{4} = 2$ at $x = 4$.

By the **disk method**, slicing the solid perpendicular to the $x$-axis at any position $x \in [0, 4]$ produces a circular cross-section of radius:

$$R(x) = y = \sqrt{x}.$$

The cross-sectional area at position $x$ is:

$$A(x) = \pi \bigl[R(x)\bigr]^2 = \pi y^2 = \pi (\sqrt{x})^2 = \pi x.$$

Integrating these cross-sectional areas from $a = 0$ to $b = 4$ gives the volume integral:

$$V = \int_{0}^{4} \pi y^2\,dx = \int_{0}^{4} \pi (\sqrt{x})^2\,dx = \pi \int_{0}^{4} x\,dx.$$

---

#### Step 2. Compute the Volume

Evaluate the definite integral using the Fundamental Theorem of Calculus:

$$\begin{aligned} V &= \pi \int_{0}^{4} x\,dx \\ &= \pi \left[ \frac{x^2}{2} \right]_{0}^{4} \\ &= \pi \left( \frac{4^2}{2} - \frac{0^2}{2} \right) \\ &= \pi \left( \frac{16}{2} - 0 \right) \\ &= 8\pi \end{aligned}$$

Thus, the volume of the solid of revolution is:

$$V = 8\pi \approx 25.1327 \text{ cubic units}.$$

*(Geometric check: The solid is a circular paraboloid of base radius $r = 2$ and height $h = 4$. By Archimedes' theorem, a paraboloid has exactly half the volume of its circumscribing cylinder: $V = \frac{1}{2}\pi r^2 h = \frac{1}{2}\pi (2)^2 (4) = 8\pi$.)*

---

#### Step 3. Explain Where the Factor $\pi y^2$ in the Integral Comes From

1. **Slicing into thin cylindrical disks (Riemann sum construction):**
   Partition the interval $[0, 4]$ into $n$ narrow subintervals of width $\Delta x$. On the $i$-th subinterval around $x_i$, the vertical segment from the $x$-axis up to the curve has length $y_i = \sqrt{x_i}$.

2. **Revolving each vertical slice creates a thin circular cylinder (disk):**
   Rotating that vertical segment of height $y_i$ and thickness $\Delta x$ a full $360^\circ$ around the $x$-axis sweeps out a flat circular disk whose:
   - **radius** is $r = y_i$ (the vertical distance from the axis of rotation $y = 0$ to the curve $y = f(x_i)$), and
   - **height (thickness)** is $h = \Delta x$.

3. **Volume of one elementary disk:**
   From elementary geometry, the volume of a right circular cylinder is $\text{base area} \times \text{thickness} = (\pi r^2) h$. Substituting $r = y$ and $h = dx$ yields the differential volume element:
   $$dV = \underbrace{\pi y^2}_{\text{cross-sectional disk area } A(x)} \cdot \underbrace{dx}_{\text{disk thickness}}.$$

```text
       Region in xy-plane                     Revolved Disk Element (dV)

               y                                          y
               ^                                          ^       .-'''-.
             2 +          * (4, 2)                        |     .'   |   '.
               |      .-' |                               |    /     | r=y \
               |   .-'  | |   y = sqrt(x)                 |   |      *------|---> x-axis
             1 +.-'     | |                               |    \     |     /   (rotation axis)
               *--------+--*---------> x                  |     '.   |   .'
               0        x  4                              |       '-...-'
                      |<->|                                       |<--->|
                        dx                                          dx
                                                           dV = pi * y^2 * dx
