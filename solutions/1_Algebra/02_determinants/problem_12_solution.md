### Exercise 12. A Parameter Revealed by a Row Operation

#### Question

For

$$
A(t) = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & t \\ 0 & 1 & 1 \end{pmatrix}
$$

find the values of $t$ for which the matrix is not invertible.

Before computing the determinant, perform the operation

$$
R_2 \leftarrow R_2 - 2R_1
$$

and use the resulting structure. At the end, explain what special thing happens to the rows for the value of the parameter you found.

---

### Solution

#### Step 1. Perform the Row Operation $R_2 \leftarrow R_2 - 2R_1$

Because adding a scalar multiple of one row to another row (a row-replacement operation) leaves the determinant completely unchanged, $\det A(t)$ equals the determinant of the transformed matrix $A'(t)$:

- Compute the new second row:
  $$
  R_2 - 2R_1 = (2 - 2(1),\; 4 - 2(2),\; t - 2(3)) = (0,\; 0,\; t - 6)
  $$

- Write the resulting matrix $A'(t)$:
  $$
  A'(t) = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 0 & t - 6 \\ 0 & 1 & 1 \end{pmatrix}
  $$

---

#### Step 2. Compute $\det A(t)$ Using the Resulting Structure

Because the first column of $A'(t)$ has zeros everywhere except in the $(1, 1)$ entry, expand by cofactors along the **first column** (or equivalently along the **second row**, which contains two zeros and only one nonzero position $(2, 3)$):

1. **Expanding along the second row ($R_2$):**
   The sign factor for position $(2, 3)$ is $(-1)^{2+3} = (-1)^5 = -1$:

   $$
   \begin{aligned}
   \det A(t) = \det A'(t)
   &= (-1)^{2+3}(t - 6) \det \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} \\
   &= -(t - 6)(1 \cdot 1 - 2 \cdot 0) \\
   &= -(t - 6)(1) \\
   &= 6 - t
   \end{aligned}
   $$

*(Alternatively, swapping $R_2 \leftrightarrow R_3$ reverses the sign of the determinant and yields the upper-triangular matrix $\begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & t - 6 \end{pmatrix}$, whose determinant is $-(1 \cdot 1 \cdot (t - 6)) = 6 - t$.)*

---

#### Step 3. Find the Value of $t$ for Which $A(t)$ Is Not Invertible

A square matrix is **not invertible** (singular) if and only if its determinant equals zero:

$$
\begin{aligned}
\det A(t) &= 0 \\
6 - t &= 0 \\
t &= 6
\end{aligned}
$$

Thus, $A(t)$ is not invertible for the single parameter value:

$$
t = 6
$$

---

#### Step 4. Explain What Special Thing Happens to the Rows When $t = 6$

Substitute $t = 6$ back into the original matrix $A(t)$ and the row-reduced matrix $A'(t)$:

$$
A(6) = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \\ 0 & 1 & 1 \end{pmatrix}, \qquad A'(6) = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \\ 0 & 1 & 1 \end{pmatrix}
$$

1. **Proportionality of Rows ($R_2 = 2R_1$):**
   In the original matrix $A(6)$, the second row $(2,\; 4,\; 6)$ becomes an **exact scalar multiple of the first row** $(1,\; 2,\; 3)$:

   $$
   R_2 = (2,\; 4,\; 6) = 2(1,\; 2,\; 3) = 2R_1
   $$

2. **Emergence of a Zero Row and Linear Dependence:**
   - Subtracting $2R_1$ from $R_2$ therefore annihilates the entire second row, producing a **row of all zeros** $(0,\; 0,\; 0)$ in $A'(6)$.
   - Consequently, the rows of $A(6)$ are **linearly dependent** ($2R_1 - R_2 + 0R_3 = \mathbf{0}$), the rank of $A(6)$ drops from $3$ to $2$, and the homogeneous system $A(6)\mathbf{x} = \mathbf{0}$ acquires infinitely many non-trivial solutions, making $A(6)$ non-invertible.