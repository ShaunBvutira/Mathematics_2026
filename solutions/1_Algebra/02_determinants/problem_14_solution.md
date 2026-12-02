### Exercise 14. A System of Equations and the Determinant

#### Question

Consider the system $Ax = b$, where

$$
A = \begin{pmatrix} 1 & 2 \\ k & 4 \end{pmatrix}.
$$

For which values of $k$ does the system have exactly one solution for every $b$? For the remaining value, give an example of a right-hand side $b$ for which the system has infinitely many solutions, and an example for which it has no solution.

---

### Solution

#### Step 1. Compute $\det(A)$ and Find When the System Has a Unique Solution

A square linear system $Ax = b$ has **exactly one solution for every right-hand side $b \in \mathbb{R}^2$** if and only if the coefficient matrix $A$ is invertible, which is equivalent to $\det(A) \neq 0$.

Compute the determinant of $A = \begin{pmatrix} 1 & 2 \\ k & 4 \end{pmatrix}$:

$$
\begin{aligned}
\det(A)
&= 1 \cdot 4 - 2 \cdot k \\
&= 4 - 2k
\end{aligned}
$$

Set $\det(A) \neq 0$ to find the values of $k$ guaranteeing a unique solution:

$$
\begin{aligned}
4 - 2k &\neq 0 \\
2k &\neq 4 \\
k &\neq 2
\end{aligned}
$$

Thus, the system $Ax = b$ has **exactly one solution for every $b$** whenever:

$$
k \neq 2 \qquad (\text{i.e., } k \in \mathbb{R} \setminus \{2\})
$$

*(For any $k \neq 2$, the unique solution is given explicitly by $x = A^{-1}b = \frac{1}{4 - 2k} \begin{pmatrix} 4 & -2 \\ -k & 1 \end{pmatrix} b$.)*

---

#### Step 2. Analyze the Remaining Singular Case ($k = 2$)

When $k = 2$, the determinant vanishes ($\det(A) = 4 - 2(2) = 0$), and the coefficient matrix becomes:

$$
A = \begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}
$$

Writing out the system $Ax = b$ with $x = \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$ and $b = \begin{pmatrix} b_1 \\ b_2 \end{pmatrix}$ gives two equations whose left-hand sides are multiples of one another ($R_2 = 2R_1$):

$$
\begin{cases}
x_1 + 2x_2 = b_1 \\
2x_1 + 4x_2 = b_2
\end{cases}
$$

Performing the row operation $R_2 \leftarrow R_2 - 2R_1$ on the augmented matrix $[A \mid b]$ yields:

$$
\left(\begin{array}{cc|c}
1 & 2 & b_1 \\
2 & 4 & b_2
\end{array}\right)
\xrightarrow{R_2 \leftarrow R_2 - 2R_1}
\left(\begin{array}{cc|c}
1 & 2 & b_1 \\
0 & 0 & b_2 - 2b_1
\end{array}\right)
$$

From the second row $0x_1 + 0x_2 = b_2 - 2b_1$, the consistency of the system depends entirely on whether $b_2 = 2b_1$:

---

#### Step 3. Provide Examples of Right-Hand Sides $b$ for $k = 2$

1. **Example for Infinitely Many Solutions (Consistent System, $b_2 = 2b_1$):**
   Choose $b_1 = 1$ and $b_2 = 2(1) = 2$, so:

   $$
   b = \begin{pmatrix} 1 \\ 2 \end{pmatrix}
   $$

   - **Verification:** The system becomes
     $$
     \begin{cases}
     x_1 + 2x_2 = 1 \\
     2x_1 + 4x_2 = 2
     \end{cases}
     $$
     The second equation is simply $2$ times the first equation (geometrically, both equations describe the **exact same line** $x_1 + 2x_2 = 1$). Setting $x_2 = t \in \mathbb{R}$ as a free parameter gives infinitely many solutions:
     $$
     \begin{pmatrix} x_1 \\ x_2 \end{pmatrix} = \begin{pmatrix} 1 - 2t \\ t \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \end{pmatrix} + t \begin{pmatrix} -2 \\ 1 \end{pmatrix}, \qquad t \in \mathbb{R}
     $$

2. **Example for No Solution (Inconsistent System, $b_2 \neq 2b_1$):**
   Choose $b_1 = 1$ and $b_2 = 3$ (since $3 \neq 2(1)$), so:

   $$
   b = \begin{pmatrix} 1 \\ 3 \end{pmatrix}
   $$

   - **Verification:** The system becomes
     $$
     \begin{cases}
     x_1 + 2x_2 = 1 \\
     2x_1 + 4x_2 = 3
     \end{cases}
     $$
     Multiplying the first equation by $2$ requires $2x_1 + 4x_2 = 2$, which directly contradicts the second equation $2x_1 + 4x_2 = 3$ (yielding the impossible row $0 = 1$ after elimination). Geometrically, the two equations represent **distinct parallel lines** that never intersect, so the solution set is empty ($\varnothing$).