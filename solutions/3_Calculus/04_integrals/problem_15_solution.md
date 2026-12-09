### Problem 15. Recovering a Function from Its Derivative and a Condition

#### Question

The function $F$ satisfies

$$
F'(x) = 2x e^{x^2}
$$

and

$$
F(0) = 3.
$$

1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0) = 3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x = 0$.

---

### Solution

#### Step 1. Recognize the Method Needed to Find $F(x)$

To recover $F(x)$ from its derivative $F'(x) = 2x e^{x^2}$, we compute the indefinite integral (general antiderivative):

$$
F(x) = \int 2x e^{x^2}\,dx.
$$

- **Chosen method:** **Integration by $u$-Substitution** (the reverse Chain Rule).
- **How to recognize it:** The integrand $2x e^{x^2}$ is a product of a composite exponential function $e^{x^2}$ (whose inner function is $g(x) = x^2$) and the **exact derivative of that inner function**, $g'(x) = 2x$. Whenever an integrand matches the pattern $f'(g(x)) \cdot g'(x)$, substituting $u = g(x)$ collapses $g'(x)\,dx$ into $du$ and reduces the integral to a single basic antiderivative.

---

#### Step 2. Determine the Entire Family of Functions with Derivative $F'(x) = 2x e^{x^2}$

Let $u = x^2$. Differentiating both sides with respect to $x$ gives:

$$
du = 2x\,dx.
$$

Substitute $u = x^2$ and $du = 2x\,dx$ into the indefinite integral:

$$
\begin{aligned}
F(x)
&= \int 2x e^{x^2}\,dx \\[6pt]
&= \int e^u\,du \\[6pt]
&= e^u + C \\[6pt]
&= e^{x^2} + C
\end{aligned}
$$

where $C \in \mathbb{R}$ is an arbitrary integration constant.

Thus, the **entire family of antiderivatives** with derivative $2x e^{x^2}$ is:

$$
F(x) = e^{x^2} + C, \qquad C \in \mathbb{R}.
$$

*(Geometrically, this represents an infinite family of vertical translates of the symmetric bell-shaped curve $y = e^{x^2}$, all sharing the exact same slope $2xe^{x^2}$ at every $x$.)*

---

#### Step 3. Use the Initial Condition $F(0) = 3$ to Determine the Constant $C$

Substitute $x = 0$ into the general formula $F(x) = e^{x^2} + C$ and set it equal to $3$:

$$
\begin{aligned}
F(0) &= 3 \\[6pt]
e^{0^2} + C &= 3 \\[6pt]
e^0 + C &= 3 \\[6pt]
1 + C &= 3 \\[6pt]
C &= 3 - 1 = 2
\end{aligned}
$$

Substituting $C = 2$ back into $F(x)$ singles out the unique particular function:

$$
F(x) = e^{x^2} + 2.
$$

---

#### Step 4. Verify the Final Result by Differentiation and Substitution of $x = 0$

1. **Verify the derivative ($F'(x) = 2x e^{x^2}$):**
   Differentiate $F(x) = e^{x^2} + 2$ using the Chain Rule and the constant rule:
   $$
   \begin{aligned}
   F'(x)
   &= \frac{d}{dx}\left(e^{x^2} + 2\right) \\[6pt]
   &= e^{x^2} \cdot \frac{d}{dx}(x^2) + 0 \\[6pt]
   &= e^{x^2} \cdot 2x \\[6pt]
   &= 2x e^{x^2} \qquad \checkmark
   \end{aligned}
   $$

2. **Verify the initial condition ($F(0) = 3$):**
   Substitute $x = 0$ into $F(x) = e^{x^2} + 2$:
   $$
   \begin{aligned}
   F(0)
   &= e^{0^2} + 2 \\[6pt]
   &= e^0 + 2 \\[6pt]
   &= 1 + 2 \\[6pt]
   &= 3 \qquad \checkmark
   \end{aligned}
   $$

Both conditions are satisfied, confirming that $F(x) = e^{x^2} + 2$ is the exact solution.
