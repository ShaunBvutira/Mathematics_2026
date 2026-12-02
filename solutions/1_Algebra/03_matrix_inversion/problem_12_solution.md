### Exercise 12. Finding Inverses Without Starting from Scratch

#### Question

It is known that

$$
A^{-1} = \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix}.
$$

Without finding $A$, compute $(3A)^{-1}$, $(A^T)^{-1}$, and $(A^2)^{-1}$. Justify each result using the appropriate property.

---

### Solution

#### 1. Compute $(3A)^{-1}$

1. **Property and Justification:**
   For any invertible matrix $A$ and any nonzero scalar $c \neq 0$, the scalar multiple $cA$ is invertible and satisfies:

   $$
   (cA)^{-1} = \frac{1}{c} A^{-1}
   $$

   *(Justification: Multiplying $(cA)$ by $\left(\frac{1}{c} A^{-1}\right)$ gives $(cA)\left(\frac{1}{c} A^{-1}\right) = \left(c \cdot \frac{1}{c}\right)(A A^{-1}) = 1 \cdot I = I$, and similarly on the left.)*

2. **Calculation:**
   Applying this property with $c = 3$:

   $$
   \begin{aligned}
   (3A)^{-1}
   &= \frac{1}{3} A^{-1} \\
   &= \frac{1}{3} \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} \\
   &= \begin{pmatrix} \dfrac{2}{3} & -\dfrac{1}{3} \\[10pt] -1 & \dfrac{2}{3} \end{pmatrix}
   \end{aligned}
   $$

---

#### 2. Compute $(A^T)^{-1}$

1. **Property and Justification:**
   For any invertible matrix $A$, its transpose $A^T$ is invertible and the inverse of the transpose equals the transpose of the inverse:

   $$
   (A^T)^{-1} = (A^{-1})^T
   $$

   *(Justification: Taking the transpose of $A A^{-1} = I$ and using $(XY)^T = Y^T X^T$ gives $(A^{-1})^T A^T = I^T = I$, and similarly $A^T (A^{-1})^T = (A^{-1} A)^T = I^T = I$.)*

2. **Calculation:**
   Transpose the given matrix $A^{-1}$ (interchanging rows and columns):

   $$
   \begin{aligned}
   (A^T)^{-1}
   &= (A^{-1})^T \\
   &= \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix}^T \\
   &= \begin{pmatrix} 2 & -3 \\ -1 & 2 \end{pmatrix}
   \end{aligned}
   $$

---

#### 3. Compute $(A^2)^{-1}$

1. **Property and Justification:**
   For any invertible matrices $X$ and $Y$ of the same size, $(XY)^{-1} = Y^{-1} X^{-1}$. Setting $X = Y = A$ yields the power-of-inverse rule:

   $$
   (A^2)^{-1} = (A \cdot A)^{-1} = A^{-1} A^{-1} = (A^{-1})^2
   $$

   *(Justification: Multiplying $A^2$ by $(A^{-1})^2$ gives $(A \cdot A)(A^{-1} \cdot A^{-1}) = A(A A^{-1})A^{-1} = A \cdot I \cdot A^{-1} = A A^{-1} = I$, and similarly $(A^{-1})^2 A^2 = I$.)*

2. **Calculation:**
   Square the given matrix $A^{-1}$ by multiplying $A^{-1}$ by itself:

   $$
   \begin{aligned}
   (A^2)^{-1}
   &= (A^{-1})^2 \\
   &= \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} \begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   2(2) + (-1)(-3) & 2(-1) + (-1)(2) \\
   (-3)(2) + 2(-3) & (-3)(-1) + 2(2)
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   4 + 3 & -2 - 2 \\
   -6 - 6 & 3 + 4
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 7 & -4 \\ -12 & 7 \end{pmatrix}
   \end{aligned}
   $$

---

#### Summary of Results

| Expression | Identity Used | Result |
| :--- | :--- | :--- |
| **$(3A)^{-1}$** | $(cA)^{-1} = \frac{1}{c}A^{-1}$ | $\begin{pmatrix} \frac{2}{3} & -\frac{1}{3} \\ -1 & \frac{2}{3} \end{pmatrix}$ |
| **$(A^T)^{-1}$** | $(A^T)^{-1} = (A^{-1})^T$ | $\begin{pmatrix} 2 & -3 \\ -1 & 2 \end{pmatrix}$ |
| **$(A^2)^{-1}$** | $(A^2)^{-1} = (A^{-1})^2$ | $\begin{pmatrix} 7 & -4 \\ -12 & 7 \end{pmatrix}$ |