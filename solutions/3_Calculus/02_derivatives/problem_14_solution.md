### Problem 14. Continuity and Differentiability of a Piecewise Function

#### Question

Investigate the behavior at $x = 0$ of

$$
f(x) = \begin{cases}
x^2, & x \ge 0, \\
ax, & x < 0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

---

### Solution

#### Step 1. Investigate Continuity at $x = 0$

A function $f$ is continuous at $x = 0$ if and only if:

$$
\lim_{x \to 0^-} f(x) = \lim_{x \to 0^+} f(x) = f(0).
$$

Evaluate each of these three quantities:

1. **Function value at $x = 0$ (using the $x \ge 0$ branch):**
   $$
   f(0) = 0^2 = 0
   $$

2. **Right-hand limit ($x \to 0^+$, where $x > 0$ so $f(x) = x^2$):**
   $$
   \lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} x^2 = 0^2 = 0
   $$

3. **Left-hand limit ($x \to 0^-$, where $x < 0$ so $f(x) = ax$):**
   $$
   \lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (ax) = a \cdot 0 = 0
   $$

Because

$$
\lim_{x \to 0^-} f(x) = 0 = \lim_{x \to 0^+} f(x) = f(0)
$$

holds regardless of the choice of the real constant $a$, the function $f(x)$ is **continuous at $x = 0$ for all real values $a \in \mathbb{R}$**.

---

#### Step 2. Investigate the One-Sided Derivatives at $x = 0$

Use the limit definitions of the right-hand derivative $f'_+(0)$ and the left-hand derivative $f'_-(0)$, noting that $f(0) = 0$:

1. **Right-hand derivative ($h \to 0^+$, so $h > 0$ and $f(h) = h^2$):**
   $$
   \begin{aligned}
   f'_+(0)
   &= \lim_{h \to 0^+} \frac{f(0 + h) - f(0)}{h} \\[6pt]
   &= \lim_{h \to 0^+} \frac{h^2 - 0}{h} \\[6pt]
   &= \lim_{h \to 0^+} h \\[6pt]
   &= 0
   \end{aligned}
   $$
   Thus, $f'_+(0) = 0$ exists for **all $a \in \mathbb{R}$**.

2. **Left-hand derivative ($h \to 0^-$, so $h < 0$ and $f(h) = ah$):**
   $$
   \begin{aligned}
   f'_-(0)
   &= \lim_{h \to 0^-} \frac{f(0 + h) - f(0)}{h} \\[6pt]
   &= \lim_{h \to 0^-} \frac{ah - 0}{h} \\[6pt]
   &= \lim_{h \to 0^-} a \\[6pt]
   &= a
   \end{aligned}
   $$
   Thus, $f'_-(0) = a$ exists for **all $a \in \mathbb{R}$**.

3. **When do the one-sided derivatives agree?**
   Both one-sided derivatives exist as finite real numbers for every $a \in \mathbb{R}$, and they agree if and only if:
   $$
   f'_-(0) = f'_+(0) \iff a = 0.
   $$

---

#### Step 3. Determine Differentiability at $x = 0$

By definition, $f'(0) = \lim_{h \to 0} \frac{f(h) - f(0)}{h}$ exists if and only if both one-sided derivatives exist and are equal ($f'_-(0) = f'_+(0)$).

- **When $a = 0$:**
  $f'_-(0) = 0$ and $f'_+(0) = 0$, so the two-sided limit exists and $f$ is **differentiable at $x = 0$**, with
  $$
  f'(0) = 0.
  $$
  *(In this case, $f(x) = x^2$ for $x \ge 0$ and $f(x) = 0$ for $x < 0$, so the line $y = 0$ meets the parabola $y = x^2$ horizontally with matching slope $0$ at the origin.)*

- **When $a \neq 0$:**
  $f'_-(0) = a \neq 0 = f'_+(0)$, so the two-sided difference quotient limit does not exist, and $f$ is **not differentiable at $x = 0$**.

---

#### Step 4. Explain Why Continuity Alone Is Not Sufficient for Differentiability

1. **Continuity only joins values, not slopes:**
   Continuity at $x = 0$ requires only that the left and right pieces meet at the **same height** ($f(0^-) = f(0^+) = f(0) = 0$), preventing a jump or hole in the graph. In $f(x)$, the line $y = ax$ (for $x < 0$) and the parabola $y = x^2$ (for $x \ge 0$) both pass through the origin $(0, 0)$ for every $a \in \mathbb{R}$, so the graph is unbroken.

2. **Differentiability requires a unique tangent line (a smooth transition without a corner):**
   For $a \neq 0$, the graph arrives at $(0, 0)$ from the left along a straight line of nonzero slope $a$, but leaves $(0, 0)$ to the right along a parabola whose tangent slope at $x = 0$ is $0$. This creates a **sharp corner (kink)** at $(0, 0)$ where two distinct half-tangents meet at a nonzero angle—so no single tangent line can approximate the curve locally near $x = 0$. Only when $a = 0$ do the incoming slope $a$ and outgoing slope $0$ match smoothly.

---

#### Summary Table

| Parameter $a$ | Left / Right Limits at $0$ | Continuous at $x = 0$? | One-Sided Derivatives at $0$ | Differentiable at $x = 0$? | Geometric Behavior at $(0, 0)$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$a = 0$** | $0 = 0 = f(0)$ | **Yes** | $f'_-(0) = 0$, $f'_+(0) = 0$ (agree) | **Yes**, $f'(0) = 0$ | Smooth horizontal join ($y = 0$ to $y = x^2$) |
| **$a \neq 0$** | $0 = 0 = f(0)$ | **Yes** | $f'_-(0) = a$, $f'_+(0) = 0$ (disagree) | **No** | Sharp corner / kink with slope jump from $a$ to $0$ |
