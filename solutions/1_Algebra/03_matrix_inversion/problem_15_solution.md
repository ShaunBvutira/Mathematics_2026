### Exercise 15. Two Methods for Solving the Same System

#### Question

For

$$
A = \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix}, \qquad b = \begin{pmatrix} 7 \\ 8 \end{pmatrix}
$$

solve $Ax = b$ in two ways:
1. using $A^{-1}b$,
2. using Gaussian elimination.

Compare both solutions, the number of essential steps, and state which method was simpler in this example.

---

### Solution

#### Method 1: Solve Using $x = A^{-1}b$

1. **Compute $\det(A)$ to check invertibility:**
   $$
   \det(A) = 2(3) - 1(1) = 6 - 1 = 5 \neq 0
   $$

2. **Compute the inverse matrix $A^{-1}$:**
   Using the $2 \times 2$ inverse formula $\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad - bc} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$:

   $$
   A^{-1} = \frac{1}{5} \begin{pmatrix} 3 & -1 \\ -1 & 2 \end{pmatrix} = \begin{pmatrix} \dfrac{3}{5} & -\dfrac{1}{5} \\[10pt] -\dfrac{1}{5} & \dfrac{2}{5} \end{pmatrix}
   $$

3. **Multiply $A^{-1}b$ to find $x = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$:**
   $$
   \begin{aligned}
   x = A^{-1}b
   &= \frac{1}{5} \begin{pmatrix} 3 & -1 \\ -1 & 2 \end{pmatrix} \begin{pmatrix} 7 \\ 8 \end{pmatrix} \\[6pt]
   &= \frac{1}{5} \begin{pmatrix} 3(7) + (-1)(8) \\ (-1)(7) + 2(8) \end{pmatrix} \\[6pt]
   &= \frac{1}{5} \begin{pmatrix} 21 - 8 \\ -7 + 16 \end{pmatrix} \\[6pt]
   &= \frac{1}{5} \begin{pmatrix} 13 \\ 9 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} \dfrac{13}{5} \\[10pt] \dfrac{9}{5} \end{pmatrix}
   \end{aligned}
   $$

---

#### Method 2: Solve Using Gaussian Elimination

Form the augmented matrix $[A \mid b]$:

$$
\left(\begin{array}{cc|c}
2 & 1 & 7 \\
1 & 3 & 8
\end{array}\right)
$$

1. **Swap rows ($R_1 \leftrightarrow R_2$) to bring a leading $1$ into the pivot position (avoiding early fractions):**
   $$
   \left(\begin{array}{cc|c}
   1 & 3 & 8 \\
   2 & 1 & 7
   \end{array}\right)
   $$

2. **Eliminate the entry below the pivot ($R_2 \leftarrow R_2 - 2R_1$):**
   $$
   R_2 - 2R_1 = (2 - 2(1),\; 1 - 2(3) \mid 7 - 2(8)) = (0,\; -5 \mid -9)
   $$

   $$
   \left(\begin{array}{cc|c}
   1 & 3 & 8 \\
   0 & -5 & -9
   \end{array}\right)
   $$

3. **Back-substitute (or reduce to RREF) to solve for $x_2$ and $x_1$:**
   - From the second row:
     $$
     -5x_2 = -9 \implies x_2 = \frac{9}{5}
     $$
   - Substitute $x_2 = \frac{9}{5}$ into the first row $x_1 + 3x_2 = 8$:
     $$
     x_1 + 3\left(\frac{9}{5}\right) = 8 \implies x_1 = 8 - \frac{27}{5} = \frac{40 - 27}{5} = \frac{13}{5}
     $$

   Thus, the solution vector is:

   $$
   x = \begin{pmatrix} \dfrac{13}{5} \\[10pt] \dfrac{9}{5} \end{pmatrix}
   $$

---

#### Comparison of Solutions, Steps, and Simplicity

1. **Comparison of Results:**
   Both methods yield the **exact same unique solution**:

   $$
   x = \begin{pmatrix} \dfrac{13}{5} \\[10pt] \dfrac{9}{5} \end{pmatrix} = \begin{pmatrix} 2.6 \\ 1.8 \end{pmatrix}
   $$

   *(Check: $2\left(\frac{13}{5}\right) + \frac{9}{5} = \frac{35}{5} = 7$ and $\frac{13}{5} + 3\left(\frac{9}{5}\right) = \frac{40}{5} = 8$.)*

2. **Comparison of Essential Steps:**

   | Aspect | Method 1: Matrix Inverse ($x = A^{-1}b$) | Method 2: Gaussian Elimination |
   | :--- | :--- | :--- |
   | **Essential Steps** | **3 steps:**<br>1. Compute $\det(A) = 5$.<br>2. Form $A^{-1} = \frac{1}{5}\begin{pmatrix} 3 & -1 \\ -1 & 2 \end{pmatrix}$.<br>3. Multiply $A^{-1}b$. | **3 steps:**<br>1. Swap $R_1 \leftrightarrow R_2$ to get a unit pivot.<br>2. Eliminate below pivot ($R_2 \leftarrow R_2 - 2R_1$).<br>3. Back-substitute for $x_2$ and $x_1$. |
   | **Work Performed** | Computes the full $2 \times 2$ inverse matrix (equivalent to solving *two* systems $Ax = e_1$ and $Ax = e_2$), then multiplies by $b$. | Works directly on the single column $b$ using integer arithmetic until the final step. |

3. **Which Method Was Simpler in This Example?**
   - **Method 1 ($x = A^{-1}b$) is slightly cleaner and more mechanical** for a single $2 \times 2$ system because the $2 \times 2$ inverse formula is immediate, keeping the $\frac{1}{5}$ factor outside until the final division avoids fraction arithmetic completely, and it requires no row-swap decisions.
   - **Method 2 (Gaussian elimination)** uses nearly the same effort here (especially after swapping $R_1 \leftrightarrow R_2$ so all elimination steps use integers) and becomes **substantially simpler and faster** for $3 \times 3$ or larger systems, where computing $A^{-1}$ explicitly takes roughly three times as much work as solving a single system $Ax = b$. (Conversely, $A^{-1}b$ becomes advantageous if you must solve $Ax = b_k$ repeatedly for many different right-hand sides $b_1, b_2, \dots, b_m$ with the same matrix $A$.)