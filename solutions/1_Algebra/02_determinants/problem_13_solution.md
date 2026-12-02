### Exercise 13. Determinant by Elimination

#### Question

Compute the determinant

$$
A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 5 & 7 \\ 1 & 0 & 2 \end{pmatrix}
$$

using elimination. Record the effect of every row operation used on the value of the determinant.

---

### Solution

#### Step 1. Elimination to Upper-Triangular Form (Tracking Every Operation)

Denote the determinant of the original matrix by $D = \det(A)$:

$$
D = \det \begin{pmatrix} 1 & 2 & 3 \\ 2 & 5 & 7 \\ 1 & 0 & 2 \end{pmatrix}
$$

1. **Eliminate entry $(2, 1)$ using row replacement $R_2 \leftarrow R_2 - 2R_1$:**
   - **Calculation:**
     $$
     R_2 - 2R_1 = (2 - 2(1),\; 5 - 2(2),\; 7 - 2(3)) = (0,\; 1,\; 1)
     $$
   - **Effect on determinant:** Adding a scalar multiple of one row to another row **does not change the determinant** ($\det \to 1 \cdot \det$).

   $$
   D = \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 0 & 2 \end{pmatrix}
   $$

2. **Eliminate entry $(3, 1)$ using row replacement $R_3 \leftarrow R_3 - R_1$:**
   - **Calculation:**
     $$
     R_3 - R_1 = (1 - 1,\; 0 - 2,\; 2 - 3) = (0,\; -2,\; -1)
     $$
   - **Effect on determinant:** Adding a scalar multiple of one row to another row **does not change the determinant** ($\det \to 1 \cdot \det$).

   $$
   D = \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & -2 & -1 \end{pmatrix}
   $$

3. **Eliminate entry $(3, 2)$ using row replacement $R_3 \leftarrow R_3 + 2R_2$:**
   - **Calculation:**
     $$
     R_3 + 2R_2 = (0 + 2(0),\; -2 + 2(1),\; -1 + 2(1)) = (0,\; 0,\; 1)
     $$
   - **Effect on determinant:** Adding a scalar multiple of one row to another row **does not change the determinant** ($\det \to 1 \cdot \det$).

   $$
   D = \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix}
   $$

---

#### Step 2. Summary of Row Operations and Their Effects

| Step | Row Operation | Type of Elementary Operation | Effect on Determinant Value |
| :--- | :--- | :--- | :--- |
| **1** | $R_2 \leftarrow R_2 - 2R_1$ | Row replacement | **No change** (multiplies by $1$) |
| **2** | $R_3 \leftarrow R_3 - R_1$ | Row replacement | **No change** (multiplies by $1$) |
| **3** | $R_3 \leftarrow R_3 + 2R_2$ | Row replacement | **No change** (multiplies by $1$) |

---

#### Step 3. Compute the Determinant from the Upper-Triangular Matrix

Because the reduced matrix is **upper triangular** (all entries below the main diagonal are zero), its determinant equals the product of its main diagonal entries:

$$
\begin{aligned}
\det(A)
&= \det \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix} \\
&= 1 \cdot 1 \cdot 1 \\
&= 1
\end{aligned}
$$

*(Quick verification by Sarrus' rule on $A$: $(1 \cdot 5 \cdot 2 + 2 \cdot 7 \cdot 1 + 3 \cdot 2 \cdot 0) - (3 \cdot 5 \cdot 1 + 1 \cdot 7 \cdot 0 + 2 \cdot 2 \cdot 2) = (10 + 14 + 0) - (15 + 0 + 8) = 24 - 23 = 1$.)*

**Conclusion:**

$$
\det(A) = 1
$$