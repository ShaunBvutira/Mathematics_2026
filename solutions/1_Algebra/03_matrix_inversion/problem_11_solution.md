### Exercise 11. Parameter and Invertibility

#### Question

For

$$
A(t) = \begin{pmatrix} 1 & t \\ t & 1 \end{pmatrix}
$$

find all $t$ for which the matrix is invertible, and then give a formula for $A(t)^{-1}$. Explain what happens to this formula at the excluded values.

---

### Solution

#### Step 1. Find All Values of $t$ for Which $A(t)$ Is Invertible

A $2 \times 2$ matrix $A(t) = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ is invertible if and only if its determinant is nonzero ($\det A(t) \neq 0$).

Compute the determinant of $A(t)$:

$$
\begin{aligned}
\det A(t)
&= \det \begin{pmatrix} 1 & t \\ t & 1 \end{pmatrix} \\
&= 1 \cdot 1 - t \cdot t \\
&= 1 - t^2
\end{aligned}
$$

Find the values of $t$ for which $\det A(t) = 0$:

$$
\begin{aligned}
1 - t^2 &= 0 \\
(1 - t)(1 + t) &= 0 \\
t = 1 \quad &\text{or} \quad t = -1
\end{aligned}
$$

Therefore, $A(t)$ is invertible for all real numbers $t$ **except** $t = 1$ and $t = -1$:

$$
t \in \mathbb{R} \setminus \{-1, 1\} \qquad (\text{i.e., } t \neq \pm 1)
$$

---

#### Step 2. Give a Formula for $A(t)^{-1}$

For an invertible $2 \times 2$ matrix $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$, its inverse is given by:

$$
M^{-1} = \frac{1}{ad - bc} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}
$$

Applying this formula to $A(t) = \begin{pmatrix} 1 & t \\ t & 1 \end{pmatrix}$ for $t \neq \pm 1$ (where $a = 1$, $b = t$, $c = t$, $d = 1$, and $\det A(t) = 1 - t^2$):

$$
A(t)^{-1} = \frac{1}{1 - t^2} \begin{pmatrix} 1 & -t \\ -t & 1 \end{pmatrix} = \begin{pmatrix} \dfrac{1}{1 - t^2} & -\dfrac{t}{1 - t^2} \\[10pt] -\dfrac{t}{1 - t^2} & \dfrac{1}{1 - t^2} \end{pmatrix}, \qquad t \neq \pm 1
$$

*(Quick verification by multiplication:)*

$$
\begin{aligned}
A(t)A(t)^{-1}
&= \frac{1}{1 - t^2} \begin{pmatrix} 1 & t \\ t & 1 \end{pmatrix} \begin{pmatrix} 1 & -t \\ -t & 1 \end{pmatrix} \\
&= \frac{1}{1 - t^2} \begin{pmatrix} 1 - t^2 & -t + t \\ t - t & -t^2 + 1 \end{pmatrix} \\
&= \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I_2
\end{aligned}
$$

---

#### Step 3. Explain What Happens at the Excluded Values $t = 1$ and $t = -1$

1. **Breakdown of the Formula (Division by Zero):**
   At both $t = 1$ and $t = -1$, the denominator $1 - t^2$ in the scalar prefactor $\frac{1}{1 - t^2}$ becomes **zero**, while every numerator in the adjugate matrix $\begin{pmatrix} 1 & -t \\ -t & 1 \end{pmatrix}$ remains nonzero ($\pm 1$). Consequently, every entry of $A(t)^{-1}$ involves division by zero ($\pm \frac{1}{0}$) and diverges to $\pm\infty$ as $t \to \pm 1$, so the formula is **undefined**.

2. **Structural Degeneracy of the Matrix $A(t)$:**
   Substituting $t = 1$ and $t = -1$ directly into $A(t)$ shows why no inverse matrix can exist:
   - **At $t = 1$:**
     $$
     A(1) = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}
     $$
     The two rows (and columns) are **identical** ($R_2 = R_1$).
   - **At $t = -1$:**
     $$
     A(-1) = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}
     $$
     The second row (and column) is the **exact negative** of the first ($R_2 = -R_1$).

   In both cases, the rows and columns of $A(t)$ become **linearly dependent** (rank drops from $2$ to $1$). Geometrically, the linear transformation $\mathbf{x} \mapsto A(\pm 1)\mathbf{x}$ collapses the entire $2$-dimensional plane $\mathbb{R}^2$ onto a single $1$-dimensional line ($y = x$ for $t = 1$, and $y = -x$ for $t = -1$), sending infinitely many nonzero vectors (such as $\binom{1}{-1}$ for $t = 1$ and $\binom{1}{1}$ for $t = -1$) to $\binom{0}{0}$. Because information is lost in this collapse, the transformation cannot be reversed, and $A(\pm 1)$ has no inverse.