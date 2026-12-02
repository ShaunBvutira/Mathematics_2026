### Exercise 15. Combining Determinant Properties

#### Question

Let $A$ and $B$ be invertible $2 \times 2$ matrices with

$$
\det A = -2, \qquad \det B = 3.
$$

Without finding the entries of the matrices, compute

$$
\det(B^{-1} A^T B).
$$

State the determinant properties you use in order and explain why the factors involving $B$ eventually cancel.

---

### Solution

#### Step 1. Apply Determinant Properties Step by Step

1. **Multiplicative Property of Determinants ($\det(XY) = \det(X)\det(Y)$):**
   Because the determinant of a product of square matrices equals the product of their individual determinants (applied twice to the three-matrix product $B^{-1} A^T B$):

   $$
   \det(B^{-1} A^T B) = \det(B^{-1}) \cdot \det(A^T) \cdot \det(B)
   $$

2. **Determinant of an Inverse Matrix ($\det(B^{-1}) = \frac{1}{\det(B)}$):**
   Since $B$ is invertible ($\det B = 3 \neq 0$), the determinant of $B^{-1}$ is the reciprocal of $\det(B)$:

   $$
   \det(B^{-1}) = \frac{1}{\det B}
   $$

3. **Determinant of a Transpose Matrix ($\det(A^T) = \det(A)$):**
   Transposing a square matrix leaves its determinant unchanged:

   $$
   \det(A^T) = \det A
   $$

4. **Substitute the Properties and Given Values:**
   Combine the three identities and plug in $\det A = -2$ and $\det B = 3$:

   $$
   \begin{aligned}
   \det(B^{-1} A^T B)
   &= \det(B^{-1}) \cdot \det(A^T) \cdot \det(B) \\
   &= \frac{1}{\det B} \cdot \det A \cdot \det B \\
   &= \frac{1}{3} \cdot (-2) \cdot 3 \\
   &= -2
   \end{aligned}
   $$

---

#### Step 2. Summary of Determinant Properties Used (in Order)

| Order | Property Name | Formula | Application in This Problem |
| :--- | :--- | :--- | :--- |
| **1** | **Product rule** | $\det(XYZ) = \det(X)\det(Y)\det(Z)$ | Splits $\det(B^{-1} A^T B)$ into $\det(B^{-1})\det(A^T)\det(B)$ |
| **2** | **Inverse rule** | $\det(B^{-1}) = (\det B)^{-1}$ | Rewrites $\det(B^{-1})$ as $\frac{1}{\det B} = \frac{1}{3}$ |
| **3** | **Transpose rule** | $\det(A^T) = \det A$ | Rewrites $\det(A^T)$ as $\det A = -2$ |

---

#### Step 3. Explain Why the Factors Involving $B$ Eventually Cancel

1. **Scalar Commutativity vs. Matrix Non-Commutativity:**
   Inside the matrix expression $B^{-1} A^T B$, the matrices $B^{-1}$ and $B$ are separated by $A^T$ and **cannot** be moved past $A^T$ to cancel directly, because matrix multiplication is non-commutative in general ($B^{-1} A^T B \neq A^T$). However, once the determinant map $\det(\cdot)$ is applied, each matrix factor turns into an **ordinary real number** (a scalar). Real-number multiplication **is commutative**, allowing us to reorder the scalar factors freely:

   $$
   \det(B^{-1}) \cdot \det(A^T) \cdot \det(B) = \bigl(\det(B^{-1}) \cdot \det(B)\bigr) \cdot \det(A^T) = \left(\frac{1}{3} \cdot 3\right) \cdot (-2) = 1 \cdot (-2) = -2
   $$

2. **Similarity Invariance and Geometric Volume Scaling:**
   - **Algebraically:** Because $B \cdot B^{-1} = I$, taking determinants gives $\det(B)\det(B^{-1}) = \det(I) = 1$, so $\det(B^{-1})$ and $\det(B)$ are multiplicative inverses in $\mathbb{R}$. More generally, any matrix $B^{-1} M B$ is **similar** to $M$, and similar matrices always share the same determinant ($\det(B^{-1} M B) = \det M$).
   - **Geometrically:** Applying $B$ scales oriented areas (volumes) by a factor of $\det B = 3$, applying $A^T$ scales oriented areas by $\det(A^T) = -2$ (doubling area and reversing orientation), and applying $B^{-1}$ scales oriented areas back by $\frac{1}{\det B} = \frac{1}{3}$—undoing the area scaling of $B$ completely and leaving only the net scaling factor $\det A = -2$.