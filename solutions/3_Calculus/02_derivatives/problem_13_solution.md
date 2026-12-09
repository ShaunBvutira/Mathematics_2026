### Problem 13. A Multi-Layer Composition

#### Question

For

$$
f(x) = e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x \longrightarrow x^2 \longrightarrow \sin(x^2) \longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

---

### Solution

#### Step 1. Write Out the Composition Layers

Decompose $f(x) = e^{\sin(x^2)}$ as a three-step evaluation pipeline from input $x$ to output $y$:

$$
x \xrightarrow{\;g_1\;} u = x^2 \xrightarrow{\;g_2\;} v = \sin(u) = \sin(x^2) \xrightarrow{\;g_3\;} y = e^v = e^{\sin(x^2)}
$$

Specifically, $f(x) = (g_3 \circ g_2 \circ g_1)(x)$, where:
- **Innermost layer ($g_1$):** $u = g_1(x) = x^2$
- **Middle layer ($g_2$):** $v = g_2(u) = \sin(u)$
- **Outermost layer ($g_3$):** $y = g_3(v) = e^v$

---

#### Step 2. Explain Why Differentiation Moves in the Reverse Order

Evaluation and differentiation move in opposite directions because of how small changes propagate through nested functions:

1. **Evaluation (Forward: Inner $\to$ Outer):**
   To compute a value $f(x)$, you must first compute $u = x^2$, then feed that number into $\sin(u)$ to get $v$, and finally feed $v$ into $e^v$. You cannot evaluate an outer layer until the inner layers have produced its input.

2. **Differentiation (Reverse: Outer $\to$ Inner):**
   Differentiation measures the sensitivity $\dfrac{dy}{dx}$ of the **final output $y$** with respect to the **initial input $x$**.
   - At the final output $y = e^v$, the outermost rate of change $\dfrac{dy}{dv} = e^v$ is written directly in terms of its own argument $v = \sin(x^2)$.
   - By the **Chain Rule**, a small perturbation $\Delta x$ causes $\Delta u \approx g_1'(x)\,\Delta x$, which in turn causes $\Delta v \approx g_2'(u)\,\Delta u$, which finally causes $\Delta y \approx g_3'(v)\,\Delta v$.
   - Writing the total rate of change from $y$ back down to $x$ peels off one layer at a time from the outside in:
     $$
     \frac{dy}{dx} = \underbrace{\frac{dy}{dv}}_{\text{outermost } (g_3')} \cdot \underbrace{\frac{dv}{du}}_{\text{middle } (g_2')} \cdot \underbrace{\frac{du}{dx}}_{\text{innermost } (g_1')}
     $$
   - Each outer derivative leaves its inner expression intact as its argument and multiplies by the derivative of that inner expression, moving step-by-step backward along the chain $y \longrightarrow v \longrightarrow u \longrightarrow x$.

---

#### Step 3. Compute the Derivative Layer by Layer

Differentiate each individual layer with respect to its own immediate variable:

1. **Outermost layer ($y = e^v$ with $v = \sin(x^2)$):**
   $$
   \frac{dy}{dv} = e^v = e^{\sin(x^2)}
   $$

2. **Middle layer ($v = \sin u$ with $u = x^2$):**
   $$
   \frac{dv}{du} = \cos u = \cos(x^2)
   $$

3. **Innermost layer ($u = x^2$):**
   $$
   \frac{du}{dx} = 2x
   $$

Multiply the three derivatives together in reverse layer order (outer $\to$ middle $\to$ inner):

$$
\begin{aligned}
f'(x)
&= \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} \\[6pt]
&= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\[6pt]
&= 2x \cos(x^2)\, e^{\sin(x^2)}
\end{aligned}
$$
