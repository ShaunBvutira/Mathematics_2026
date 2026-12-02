### Exercise 11. Shortening the Calculation with Row Operations

#### Question

Compute

$$
\det \begin{pmatrix} 1 & 2 & 3 \\ 1 & 3 & 4 \\ 1 & 4 & 6 \end{pmatrix}
$$

by first performing row operations that create as many zeros as possible. State which operations do not change the determinant.

---

### Solution

#### Step 1. State Which Row Operations Leave the Determinant Unchanged

Of the three elementary row operations, **only row replacement** preserves the value of the determinant without any scaling or sign change:

1. **Row replacement ($R_i \to R_i + kR_j$ with $i \neq j$):** Adding a scalar multiple of one row to another row **does not change the determinant** ($\det(A') = \det(A)$).
2. *(Contrast with the other two operations, which **do** alter the determinant:)*
   - **Row swap ($R_i \leftrightarrow R_j$, $i \neq j$):** Multiplies the determinant by $-1$ ($\det(A') = -\det(A)$).
   - **Row scaling ($R_i \to kR_i$, $k \neq 0$):** Multiplies the determinant by $k$ ($\det(A') = k\det(A)$).

Therefore, we use **only row-replacement operations** ($R_i \to R_i + kR_j$) to introduce zeros while keeping the determinant strictly equal at every step.

---

#### Step 2. Perform Row Operations to Create Zeros

Let $D = \det \begin{pmatrix} 1 & 2 & 3 \\ 1 & 3 & 4 \\ 1 & 4 & 6 \end{pmatrix}$.

1. **Eliminate the entries below the $(1, 1)$ pivot:**
   Apply $R_2 \to R_2 - R_1$ and $R_3 \to R_3 - R_1$:
   - New $R_2$: $(1 - 1,\; 3 - 2,\; 4 - 3) = (0,\; 1,\; 1)$
   - New $R_3$: $(1 - 1,\; 4 - 2,\; 6 - 3) = (0,\; 2,\; 3)$

   $$
   D = \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 2 & 3 \end{pmatrix}
   $$

2. **Eliminate the $(3, 2)$ entry below the $(2, 2)$ pivot:**
   Apply $R_3 \to R_3 - 2R_2$:
   - New $R_3$: $(0 - 2(0),\; 2 - 2(1),\; 3 - 2(1)) = (0,\; 0,\; 1)$

   $$
   D = \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix}
   $$

*(Optional — we can even zero out the entries above the diagonal using $R_2 \to R_2 - R_3$, $R_1 \to R_1 - 3R_3$, and $R_1 \to R_1 - 2R_2$ to obtain the identity matrix $I_3$, though upper-triangular form already suffices.)*

---

#### Step 3. Compute the Determinant

Because the matrix is now **upper triangular** (all entries below the main diagonal are zero), its determinant is simply the product of its main diagonal entries:

$$
\begin{aligned}
D
&= \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix} \\
&= 1 \cdot 1 \cdot 1 \\
&= 1
\end{aligned}
$$

*(Equivalently, expanding by cofactors down the first column twice yields $1 \cdot \det \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = 1 \cdot (1 \cdot 1 - 1 \cdot 0) = 1$.)*

**Conclusion:**

$$
\det \begin{pmatrix} 1 & 2 & 3 \\ 1 & 3 & 4 \\ 1 & 4 & 6 \end{pmatrix} = 1
$$