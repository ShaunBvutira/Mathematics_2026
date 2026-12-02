### Problem 5. Distance from Velocity

#### Question

The velocity of a car during the first five seconds is described by the function

$$
v(t) = 4t + 2 \quad [\text{m}/\text{s}].
$$

Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

---

### Solution

#### Step 1. Confirm Positive Velocity on $[0, 5]$ and Compute the Distance Traveled

The phrase "during the first five seconds" specifies the time interval $t \in [0, 5]$. Throughout this interval, $t \ge 0$, so the velocity is strictly positive:

$$
v(t) = 4t + 2 \ge 2 > 0 \qquad \text{for all } t \in [0, 5]
$$

Because $v(t) > 0$ on the entire interval $[0, 5]$, the car moves strictly forward without turning around, so the **distance traveled** $D$ equals the definite integral of velocity from $t = 0$ to $t = 5$:

$$
\begin{aligned}
D
&= \int_{0}^{5} v(t) \, dt \\
&= \int_{0}^{5} (4t + 2) \, dt \\
&= \left[ 2t^2 + 2t \right]_{0}^{5} \\
&= \bigl(2(5)^2 + 2(5)\bigr) - \bigl(2(0)^2 + 2(0)\bigr) \\
&= (50 + 10) - 0 \\
&= 60\,\text{m}
\end{aligned}
$$

*(Geometric check: On $[0, 5]$, $v(t) = 4t + 2$ forms a trapezoid of width $\Delta t = 5\,\text{s}$ and heights $v(0) = 2\,\text{m}/\text{s}$ and $v(5) = 22\,\text{m}/\text{s}$, giving area $\frac{2 + 22}{2} \cdot 5 = 60\,\text{m}$.)*

---

#### Step 2. Explain Why the Integral of Velocity Gives the Change in Position

1. **Accumulating Infinitesimal Displacements (Riemann Sums):**
   Divide $[0, 5]$ into $n$ subintervals of duration $\Delta t = \frac{5}{n}$. Over a very short time $\Delta t$, the velocity is nearly constant at $v(t_k^*)$, so the car's small change in position is $\Delta s_k \approx v(t_k^*) \, \Delta t$. Summing across all subintervals and letting $\Delta t \to 0$ gives the exact total change in position:

   $$
   \Delta s = \lim_{n \to \infty} \sum_{k=1}^{n} v(t_k^*) \, \Delta t = \int_{0}^{5} v(t) \, dt
   $$

2. **Net Change Theorem (Fundamental Theorem of Calculus):**
   Velocity is the derivative of position ($s'(t) = v(t)$), so position $s(t)$ is an antiderivative of $v(t)$. Integrating the rate of change over $[0, 5]$ therefore yields the net change in position:

   $$
   \int_{0}^{5} v(t) \, dt = \int_{0}^{5} s'(t) \, dt = s(5) - s(0) = \Delta s
   $$

---

#### Step 3. How Distance Differs from Displacement If Velocity Changes Sign

If $v(t)$ also takes negative values on part of $[a, b]$, the car **reverses direction** and moves backward during those subintervals, so **displacement** and **total distance traveled** are no longer equal:

1. **Displacement ($\Delta s = \int_{a}^{b} v(t) \, dt = s(b) - s(a)$):**
   The plain integral of velocity continues to give **net displacement** (overall change in position from start to finish). Intervals where $v(t) > 0$ add positive position change, whereas intervals where $v(t) < 0$ add negative position change and **cancel out** forward motion (for instance, driving $30\,\text{m}$ forward and $10\,\text{m}$ backward gives a net displacement of $30 - 10 = 20\,\text{m}$).

2. **Total Distance Traveled ($D = \int_{a}^{b} |v(t)| \, dt$):**
   Distance measures the **total path length covered** regardless of direction and cannot cancel out (in the example above, total distance is $30 + 10 = 40\,\text{m}$). Therefore, instead of integrating velocity $v(t)$, we must integrate **speed** $|v(t)|$:

   $$
   D = \int_{a}^{b} |v(t)| \, dt
   $$

   In practice, this requires finding all times $t_i \in (a, b)$ where $v(t_i) = 0$ and changes sign, splitting $[a, b]$ at those turning points, and summing the absolute values of the integrals on each subinterval (integrating $-v(t)$ wherever $v(t) < 0$).