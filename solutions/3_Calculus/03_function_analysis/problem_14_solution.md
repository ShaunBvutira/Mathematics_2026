### Problem 14. Reconstructing Information from the Derivative

#### Question

It is known that

$$f'(x) = (x - 1)(x + 2).$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$$

verify that $g'(x) = (x - 1)(x + 2)$, and compare the specific graph with the earlier qualitative sketch.

---

### Solution

#### Step 1. Find Critical Points and Sign of $f'(x)$

Given $f'(x) = (x - 1)(x + 2)$:

1. **Critical points ($f'(x) = 0$):**
   $$(x - 1)(x + 2) = 0 \implies x_1 = -2 \qquad \text{and} \qquad x_2 = 1$$

2. **Sign chart of $f'(x) = (x - 1)(x + 2)$:**
   Since $f'(x)$ is an upward-opening parabola with roots at $x = -2$ and $x = 1$:

   | Interval | Sign of $(x + 2)$ | Sign of $(x - 1)$ | Sign of $f'(x)$ | Monotonicity of $f(x)$ |
   | :--- | :---: | :---: | :---: | :--- |
   | **$(-\infty, -2)$** | $-$ | $-$ | **$+$** | **Strictly increasing** |
   | **$(-2, 1)$** | $+$ | $-$ | **$-$** | **Strictly decreasing** |
   | **$(1, \infty)$** | $+$ | $+$ | **$+$** | **Strictly increasing** |

---

#### Step 2. Determine Monotonicity Intervals, Locations of Extrema, and Inflection Point

1. **Monotonicity intervals:**
   - $f$ is **strictly increasing** on $(-\infty, -2]$ and on $[1, \infty)$.
   - $f$ is **strictly decreasing** on $[-2, 1]$.

2. **Locations and character of local extrema (by the First Derivative Test):**
   - **At $x = -2$:** $f'(x)$ changes sign from **positive** ($x < -2$) to **negative** ($x > -2$), so $f$ has a **local maximum at $x = -2$**.
   - **At $x = 1$:** $f'(x)$ changes sign from **negative** ($x < 1$) to **positive** ($x > 1$), so $f$ has a **local minimum at $x = 1$**.

3. **Concavity and inflection point (from $f''(x)$):**
   Expanding $f'(x) = x^2 + x - 2$ and differentiating gives:
   $$f''(x) = 2x + 1$$
   - $f''(x) = 0 \implies x = -\frac{1}{2}$ (the midpoint between $-2$ and $1$).
   - For $x < -\frac{1}{2}$, $f''(x) < 0$ (**concave down**); for $x > -\frac{1}{2}$, $f''(x) > 0$ (**concave up**).
   - Thus, every antiderivative $f$ has an **inflection point at $x = -\frac{1}{2}$**.

4. **Qualitative sketch of $y = f(x)$ (determined up to an arbitrary vertical shift $+C$):**

```text
          Qualitative Sketch of f(x) (up to vertical shift C)

                         y
                         ^
             Local Max   |           /
             at x = -2   |          /
               .-*-.     |         /
              /     \    |        /
             /       * <-+-------/--- Inflection point at x = -1/2
            /         \  |      /
  ---------+-----------\-+-----/----------> x
          / -2        0 \    1/
         /               '-*-'
        /              Local Min
                        at x = 1
