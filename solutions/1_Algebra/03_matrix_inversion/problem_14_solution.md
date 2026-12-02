### Exercise 14. A Matrix That Is Its Own Inverse

#### Question

Assume that a square matrix $A$ satisfies

$$
A^2 = I.
$$

Show that

$$
A^{-1} = A.
$$

Then give an example of a $2 \times 2$ matrix different from $I$ and $-I$ that satisfies this condition, and verify it by multiplication.

---

### Solution

#### Step 1. Show That $A^2 = I$ Implies $A^{-1} = A$

By definition, a square matrix $A$ is invertible with inverse $B$ if and only if $B$ is a square matrix of the same size satisfying both

$$
AB = I \qquad \text{and} \qquad BA = I,
$$

in which case we write $A^{-1} = B$.

Given that $A$ is a square matrix satisfying $A^2 = I$, rewrite $A^2$ as the product $A \cdot A$:

$$
A \cdot A = I
$$

Setting $B = A$, both required conditions ($AB = A \cdot A = I$ and $BA = A \cdot A = I$) are satisfied simultaneously. Because the inverse of an invertible matrix is unique, it follows immediately that $A$ is invertible and

$$
A^{-1} = A.
$$

---

#### Step 2. Give a $2 \times 2$ Example Different from $I$ and $-I$

Consider the reflection across the $x$-axis (or the permutation/reflection matrix across the line $y = x$):

$$
A = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
$$

*(Note: $A \neq \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I$ and $A \neq \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix} = -I$. Other valid examples include $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$, or any $2 \times 2$ reflection matrix $\begin{pmatrix} \cos(2\theta) & \sin(2\theta) \\ \sin(2\theta) & -\cos(2\theta) \end{pmatrix}$.)*

---

#### Step 3. Verify the Example by Multiplication

Compute $A^2 = A \cdot A$:

$$
\begin{aligned}
A^2
&= \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \\[6pt]
&= \begin{pmatrix}
1(1) + 0(0) & 1(0) + 0(-1) \\
0(1) + (-1)(0) & 0(0) + (-1)(-1)
\end{pmatrix} \\[6pt]
&= \begin{pmatrix}
1 + 0 & 0 + 0 \\
0 + 0 & 0 + 1
\end{pmatrix} \\[6pt]
&= \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I
\end{aligned}
$$

Since $A^2 = I$, we confirm that $A^{-1} = A = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$.

**Geometric Interpretation:** Matrices satisfying $A^2 = I$ are called **involutory matrices**. Geometrically, $A = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ reflects a vector $\begin{pmatrix} x \\ y \end{pmatrix}$ across the $x$-axis to $\begin{pmatrix} x \\ -y \end{pmatrix}$; applying the exact same reflection a second time flips the $y$-coordinate back to $\begin{pmatrix} x \\ y \end{pmatrix}$, undoing the transformation.