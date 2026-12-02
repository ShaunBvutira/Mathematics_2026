### Exercise 14. Rotation Matrices

#### Question

The matrix for a rotation through an angle $\theta$ is

$$
R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}.
$$

Compute $R(\alpha)R(\beta)$ and, using the angle-sum formulas for sine and cosine, show that

$$
R(\alpha)R(\beta) = R(\alpha + \beta).
$$

Explain the result geometrically.

---

### Solution

#### Step 1. Compute the Matrix Product $R(\alpha)R(\beta)$

Write out $R(\alpha)$ and $R(\beta)$ explicitly and multiply rows by columns:

$$
\begin{aligned}
R(\alpha)R(\beta)
&= \begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix} \begin{pmatrix} \cos\beta & -\sin\beta \\ \sin\beta & \cos\beta \end{pmatrix} \\[8pt]
&= \begin{pmatrix}
(\cos\alpha)(\cos\beta) + (-\sin\alpha)(\sin\beta) & (\cos\alpha)(-\sin\beta) + (-\sin\alpha)(\cos\beta) \\
(\sin\alpha)(\cos\beta) + (\cos\alpha)(\sin\beta) & (\sin\alpha)(-\sin\beta) + (\cos\alpha)(\cos\beta)
\end{pmatrix} \\[8pt]
&= \begin{pmatrix}
\cos\alpha\cos\beta - \sin\alpha\sin\beta & -(\sin\alpha\cos\beta + \cos\alpha\sin\beta) \\
\sin\alpha\cos\beta + \cos\alpha\sin\beta & \cos\alpha\cos\beta - \sin\alpha\sin\beta
\end{pmatrix}
\end{aligned}
$$

---

#### Step 2. Apply the Angle-Sum Formulas to Show $R(\alpha)R(\beta) = R(\alpha + \beta)$

Recall the trigonometric angle-sum identities for cosine and sine:

$$
\begin{aligned}
\cos(\alpha + \beta) &= \cos\alpha\cos\beta - \sin\alpha\sin\beta \\
\sin(\alpha + \beta) &= \sin\alpha\cos\beta + \cos\alpha\sin\beta
\end{aligned}
$$

Substitute both identities directly into the four entries of the matrix product obtained in Step 1:

$$
\begin{aligned}
R(\alpha)R(\beta)
&= \begin{pmatrix}
\cos(\alpha + \beta) & -\sin(\alpha + \beta) \\
\sin(\alpha + \beta) & \cos(\alpha + \beta)
\end{pmatrix} \\[8pt]
&= R(\alpha + \beta)
\end{aligned}
$$

This proves that $R(\alpha)R(\beta) = R(\alpha + \beta)$ for all real angles $\alpha$ and $\beta$.

---

#### Step 3. Geometric Explanation

1. **Composition of Rotations in the Plane:**
   When a matrix product $R(\alpha)R(\beta)$ acts on a vector $\mathbf{v} \in \mathbb{R}^2$, we evaluate from right to left:

   $$
   \bigl(R(\alpha)R(\beta)\bigr)\mathbf{v} = R(\alpha)\bigl(R(\beta)\mathbf{v}\bigr)
   $$

   - First, $R(\beta)$ rotates the vector $\mathbf{v}$ counterclockwise about the origin through angle $\beta$.
   - Second, $R(\alpha)$ rotates that resulting vector counterclockwise about the origin through an additional angle $\alpha$.
   - Performing two consecutive counterclockwise rotations about the origin by $\beta$ and then $\alpha$ leaves the vector at the exact same position as performing a **single rotation through the combined angle $\alpha + \beta$**, represented by $R(\alpha + \beta)$.

2. **Commutativity of 2D Rotations:**
   Because addition of angles is commutative ($\alpha + \beta = \beta + \alpha$), it follows immediately that $R(\alpha)R(\beta) = R(\alpha + \beta) = R(\beta + \alpha) = R(\beta)R(\alpha)$—unlike general $2 \times 2$ matrices (or 3D rotations about different axes), two rotations in the 2D plane about the same origin commute.