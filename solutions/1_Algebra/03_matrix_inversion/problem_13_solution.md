### Exercise 13. Undoing a Composite Transformation

#### Question

The matrices

$$
S = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}, \qquad H = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}
$$

describe nonuniform scaling and shear. For $T = HS$, find $T^{-1}$ in two ways:
1. first compute $T$, then its inverse,
2. use $(HS)^{-1} = S^{-1} H^{-1}$.

Compare the results. Additionally compute $H^{-1} S^{-1}$ and verify that the incorrect order gives a different matrix. Explain the rule: "when undoing a composition of operations, we undo them from the end."

---

### Solution

#### Method 1: First Compute $T = HS$, Then Find Its Inverse

1. **Compute the composite matrix $T = HS$:**
   Multiply $H$ on the left by $S$ on the right:

   $$
   \begin{aligned}
   T = HS
   &= \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 1(2) + 1(0) & 1(0) + 1(1) \\ 0(2) + 1(0) & 0(0) + 1(1) \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

2. **Compute $T^{-1}$ directly from $T$:**
   First find $\det(T)$:

   $$
   \det(T) = 2(1) - 1(0) = 2 \neq 0
   $$

   Using the $2 \times 2$ inverse formula $\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad - bc} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$:

   $$
   \begin{aligned}
   T^{-1}
   &= \frac{1}{2} \begin{pmatrix} 1 & -1 \\ 0 & 2 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} \dfrac{1}{2} & -\dfrac{1}{2} \\[10pt] 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

---

#### Method 2: Use the Reverse-Order Inverse Formula $(HS)^{-1} = S^{-1} H^{-1}$

1. **Find the individual inverses $S^{-1}$ and $H^{-1}$:**
   - **Inverse of scaling $S = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$ ($\det S = 2$):**
     $$
     S^{-1} = \frac{1}{2} \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix} = \begin{pmatrix} \dfrac{1}{2} & 0 \\[10pt] 0 & 1 \end{pmatrix}
     $$
     *(Geometrically, stretching $x$ by a factor of $2$ is undone by compressing $x$ by a factor of $\frac{1}{2}$.)*

   - **Inverse of shear $H = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ($\det H = 1$):**
     $$
     H^{-1} = \frac{1}{1} \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix}
     $$
     *(Geometrically, shearing $x \mapsto x + y$ is undone by shearing in the opposite direction $x \mapsto x - y$.)*

2. **Multiply in reverse order $S^{-1} H^{-1}$:**
   $$
   \begin{aligned}
   S^{-1} H^{-1}
   &= \begin{pmatrix} \dfrac{1}{2} & 0 \\[10pt] 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} \\[8pt]
   &= \begin{pmatrix}
   \dfrac{1}{2}(1) + 0(0) & \dfrac{1}{2}(-1) + 0(1) \\[10pt]
   0(1) + 1(0) & 0(-1) + 1(1)
   \end{pmatrix} \\[8pt]
   &= \begin{pmatrix} \dfrac{1}{2} & -\dfrac{1}{2} \\[10pt] 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 3. Compare Results and Compute the Incorrect Order $H^{-1} S^{-1}$

1. **Comparison of Method 1 and Method 2:**
   Both methods yield the **exact same matrix**:

   $$
   T^{-1} = (HS)^{-1} = S^{-1} H^{-1} = \begin{pmatrix} \dfrac{1}{2} & -\dfrac{1}{2} \\[10pt] 0 & 1 \end{pmatrix}
   $$

2. **Compute $H^{-1} S^{-1}$ (the incorrect order):**
   $$
   \begin{aligned}
   H^{-1} S^{-1}
   &= \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} \dfrac{1}{2} & 0 \\[10pt] 0 & 1 \end{pmatrix} \\[8pt]
   &= \begin{pmatrix}
   1\left(\dfrac{1}{2}\right) + (-1)(0) & 1(0) + (-1)(1) \\[10pt]
   0\left(\dfrac{1}{2}\right) + 1(0) & 0(0) + 1(1)
   \end{pmatrix} \\[8pt]
   &= \begin{pmatrix} \dfrac{1}{2} & -1 \\[10pt] 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

3. **Verify That $H^{-1} S^{-1} \neq T^{-1}$:**
   Comparing the $(1, 2)$ entries shows that $-\frac{1}{2} \neq -1$, so:

   $$
   H^{-1} S^{-1} = \begin{pmatrix} \dfrac{1}{2} & -1 \\[10pt] 0 & 1 \end{pmatrix} \neq \begin{pmatrix} \dfrac{1}{2} & -\dfrac{1}{2} \\[10pt] 0 & 1 \end{pmatrix} = T^{-1}
   $$

   Moreover, multiplying $T$ by the incorrect order $H^{-1} S^{-1}$ fails to return the identity matrix $I_2$:

   $$
   T (H^{-1} S^{-1}) = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} \dfrac{1}{2} & -1 \\[10pt] 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \end{pmatrix} \neq \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}
   $$

---

#### Step 4. Explanation of the Rule: "When Undoing a Composition of Operations, We Undo Them from the End"

1. **Tracking a Vector Step by Step:**
   Because matrix multiplication acts on column vectors from **right to left**, applying $T = HS$ to a vector $\mathbf{v} = \begin{pmatrix} x \\ y \end{pmatrix}$ performs two operations in chronological order:

   $$
   T\mathbf{v} = H(S\mathbf{v})
   $$

   - **Step 1 (first applied):** $S$ stretches the $x$-coordinate by $2$:
     $$
     \begin{pmatrix} x \\ y \end{pmatrix} \xrightarrow{\;S\;} \begin{pmatrix} 2x \\ y \end{pmatrix}
     $$
   - **Step 2 (last applied):** $H$ adds the $y$-coordinate to the already-stretched $x$-coordinate:
     $$
     \begin{pmatrix} 2x \\ y \end{pmatrix} \xrightarrow{\;H\;} \begin{pmatrix} 2x + y \\ y \end{pmatrix}
     $$

2. **Why We Must Undo from the Last Operation Backward:**
   To recover the original vector $\begin{pmatrix} x \\ y \end{pmatrix}$ from the output $\begin{pmatrix} 2x + y \\ y \end{pmatrix}$, you cannot divide the $x$-coordinate by $2$ first—if you do ($H^{-1}S^{-1}$), you divide $y$ by $2$ as well, getting $\begin{pmatrix} x + \frac{1}{2}y \\ y \end{pmatrix}$ and leaving $\begin{pmatrix} x - \frac{1}{2}y \\ y \end{pmatrix}$ after subtracting $y$. Instead, you must peel off the **most recently applied transformation first** ("socks and shoes" principle):
   - **First undo $H$ (via $H^{-1}$):** Subtract $y$ from $2x + y$ to recover $2x$:
     $$
     \begin{pmatrix} 2x + y \\ y \end{pmatrix} \xrightarrow{\;H^{-1}\;} \begin{pmatrix} 2x \\ y \end{pmatrix}
     $$
   - **Then undo $S$ (via $S^{-1}$):** Divide $2x$ by $2$ to recover $x$:
     $$
     \begin{pmatrix} 2x \\ y \end{pmatrix} \xrightarrow{\;S^{-1}\;} \begin{pmatrix} x \\ y \end{pmatrix}
     $$

   Algebraically, placing $S^{-1} H^{-1}$ to the left of $HS$ lets the adjacent inner pair cancel first, followed by the outer pair:

   $$
   (S^{-1} H^{-1})(HS) = S^{-1}(H^{-1} H)S = S^{-1} I S = S^{-1} S = I
   $$