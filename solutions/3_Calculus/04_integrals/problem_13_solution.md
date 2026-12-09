### Problem 13. An Integral Depending on the Upper Limit

#### Question

Let

$$F(x) = \int_{0}^{x} (t^2 + 1)\,dt.$$

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

---

### Solution

#### Step 1. Determine $F(x)$ Explicitly

First find a basic antiderivative of the integrand $f(t) = t^2 + 1$ with respect to the dummy variable $t$:

$$\int (t^2 + 1)\,dt = \frac{t^3}{3} + t + C$$

Now apply the evaluation part of the Fundamental Theorem of Calculus from the lower limit $t = 0$ to the variable upper limit $t = x$:

$$\begin{aligned} F(x) &= \int_{0}^{x} (t^2 + 1)\,dt \\ &= \left[ \frac{t^3}{3} + t \right]_{0}^{x} \\ &= \left(\frac{x^3}{3} + x\right) - \left(\frac{0^3}{3} + 0\right) \\ &= \frac{x^3}{3} + x \end{aligned}$$

Thus, for every $x \in \mathbb{R}$, the accumulation function is:

$$F(x) = \frac{x^3}{3} + x$$

---

#### Step 2. Compute $F'(x)$ and Compare with the Integrand

Differentiate $F(x) = \dfrac{x^3}{3} + x$ with respect to $x$:

$$\begin{aligned} F'(x) &= \frac{d}{dx}\left(\frac{x^3}{3} + x\right) \\ &= \frac{3x^2}{3} + 1 \\ &= x^2 + 1 \end{aligned}$$

- **Comparison with the integrand:**
  The integrand inside the integral is $f(t) = t^2 + 1$. Differentiating the accumulation function $F(x)$ returns the **exact original integrand evaluated at the upper limit $x$**:
  $$F'(x) = f(x) = x^2 + 1.$$
  This directly illustrates **Part 1 of the Fundamental Theorem of Calculus**: differentiation undoes integration with a variable upper limit.

---

#### Step 3. Explain Why the Height of the Function Describes the Local Rate of Increase of Accumulated Area

1. **Geometric meaning of $\Delta F = F(x + h) - F(x)$:**
   Because $f(t) = t^2 + 1 > 0$ everywhere, $F(x) = \int_0^x (t^2 + 1)\,dt$ represents the total geometric area under the curve $y = t^2 + 1$ from $t = 0$ to $t = x$. When the right boundary advances slightly from $x$ to $x + h$ ($h > 0$), the newly added area is a thin vertical strip of width $h$:
   $$\Delta F = F(x + h) - F(x) = \int_{x}^{x + h} (t^2 + 1)\,dt$$

2. **Approximating the thin strip by a rectangle of height $f(x)$:**
   Over a very narrow horizontal step $h$, the continuous curve $y = t^2 + 1$ stays nearly flat at its height $f(x) = x^2 + 1$. Therefore, the thin area strip is closely approximated by a rectangle of **width $h$** and **height $f(x)$**:
   $$\Delta F \approx \underbrace{f(x)}_{\text{height}} \cdot \underbrace{h}_{\text{width}}$$

3. **Dividing by $h$ and taking $h \to 0$:**
   Dividing both sides by the horizontal step $h$ gives the average rate at which area accumulates per unit length:
   $$\frac{F(x + h) - F(x)}{h} \approx f(x)$$
   As $h \to 0$, the error between the curved strip and the rectangle of height $f(x)$ vanishes, leaving:
   $$F'(x) = \lim_{h \to 0} \frac{F(x + h) - F(x)}{h} = f(x) = x^2 + 1.$$

```text
          y
          ^
          |                   .-'  y = t^2 + 1
          |               .-'  |
     f(x) + - - - - - - *------+  <-- Height f(x) = x^2 + 1 sets the
          |           .'|//////|      rate of area gain per unit width
          |        .-'  |//////|
        1 +-----*'      |//////|  New area strip: dF ~ f(x) * dx
          |     |  F(x) |//////|
  --------+-----+-------+------+-----> t
                0       x    x + h
                        |<-h->|
