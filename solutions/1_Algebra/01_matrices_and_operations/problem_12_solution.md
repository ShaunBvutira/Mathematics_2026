### Exercise 12. Formula for a Matrix Power

#### Question

Let

$$
A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}.
$$

Compute $A^2$, $A^3$, and $A^4$, and use them to formulate a conjecture for $A^n$. Then do not stop after checking one more case: assume the formula is true for $n$, multiply by $A$, and explain why you obtain exactly the formula for $n + 1$.

---

### Solution

#### Step 1. Compute $A^2$, $A^3$, and $A^4$

1. **Compute $A^2 = A \cdot A$:**
   $$
   \begin{aligned}
   A^2
   &= \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 \cdot 1 + 1 \cdot 0 & 1 \cdot 1 + 1 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

2. **Compute $A^3 = A^2 \cdot A$:**
   $$
   \begin{aligned}
   A^3
   &= \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 \cdot 1 + 2 \cdot 0 & 1 \cdot 1 + 2 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

3. **Compute $A^4 = A^3 \cdot A$:**
   $$
   \begin{aligned}
   A^4
   &= \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 \cdot 1 + 3 \cdot 0 & 1 \cdot 1 + 3 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 2. Formulate a Conjecture for $A^n$

Comparing the sequence of powers:

$$
A^1 = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \qquad A^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}, \qquad A^3 = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix}, \qquad A^4 = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}
$$

we observe that the main diagonal entries remain $1$, the lower-left entry remains $0$, and the upper-right entry equals the exponent.

**Conjecture:** For every positive integer $n \ge 1$ (and in fact for every integer $n \ge 0$, using $A^0 = I$),

$$
A^n = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}.
$$

---

#### Step 3. Prove the Conjecture by Mathematical Induction

1. **Base Case ($n = 1$):**
   For $n = 1$, the formula gives

   $$
   A^1 = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = A,
   $$

   which holds trivially.

2. **Inductive Hypothesis:**
   Fix an arbitrary positive integer $n \ge 1$ and assume that the formula holds for $n$:

   $$
   A^n = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}.
   $$

3. **Inductive Step ($n \to n + 1$):**
   Compute $A^{n+1}$ by multiplying the inductive expression for $A^n$ by $A$:

   $$
   \begin{aligned}
   A^{n+1}
   &= A^n \cdot A \\
   &= \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 \cdot 1 + n \cdot 0 & 1 \cdot 1 + n \cdot 1 \\ 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 + 0 & 1 + n \\ 0 + 0 & 0 + 1 \end{pmatrix} \\
   &= \begin{pmatrix} 1 & n + 1 \\ 0 & 1 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 4. Explain Why This Produces Exactly the Formula for $n + 1$

1. **Entry-by-Entry Algebraic Mechanism:**
   - **Entry $(1, 1)$:** $1 \cdot 1 + n \cdot 0 = 1$ because the $0$ in the lower-left corner of $A$ annihilates $n$.
   - **Entry $(1, 2)$:** $1 \cdot 1 + n \cdot 1 = n + 1$ because multiplying the top row $(1 \quad n)$ by the right column $\binom{1}{1}$ adds $1$ to the existing upper-right entry $n$ at every single step.
   - **Entry $(2, 1)$:** $0 \cdot 1 + 1 \cdot 0 = 0$ because the product of two upper-triangular matrices remains upper-triangular.
   - **Entry $(2, 2)$:** $0 \cdot 1 + 1 \cdot 1 = 1$.

2. **Why Induction Replaces Case-by-Case Checking:**
   Checking $A^5$ or $A^{10}$ only verifies finitely many individual numbers. By treating $n$ as an arbitrary positive integer and showing that $A^n = \begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix} \implies A^{n+1} = \begin{pmatrix} 1 & n+1 \\ 0 & 1 \end{pmatrix}$, we establish an unbroken logical chain: since the formula holds for $n = 1$, it must hold for $n = 2$, hence for $n = 3$, and by induction for **all** positive integers $n \ge 1$.