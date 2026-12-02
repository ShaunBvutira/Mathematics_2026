### Exercise 11. When Do Matrices Commute?

#### Question

Given

$$
A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} a & b \\ c & d \end{pmatrix}.
$$

Find the conditions on $a, b, c, d$ under which $AB = BA$. Describe the general form of all such matrices $B$.

---

### Solution

#### Step 1. Compute Both Matrix Products $AB$ and $BA$

1. **Left-hand product $AB$:**
   Multiply rows of $A$ by columns of $B$:

   $$
   \begin{aligned}
   AB
   &= \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} a & b \\ c & d \end{pmatrix} \\
   &= \begin{pmatrix} 1 \cdot a + 1 \cdot c & 1 \cdot b + 1 \cdot d \\ 0 \cdot a + 1 \cdot c & 0 \cdot b + 1 \cdot d \end{pmatrix} \\
   &= \begin{pmatrix} a + c & b + d \\ c & d \end{pmatrix}
   \end{pmatrix}
   $$

2. **Right-hand product $BA$:**
   Multiply rows of $B$ by columns of $A$:

   $$
   \begin{aligned}
   BA
   &= \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \\
   &= \begin{pmatrix} a \cdot 1 + b \cdot 0 & a \cdot 1 + b \cdot 1 \\ c \cdot 1 + d \cdot 0 & c \cdot 1 + d \cdot 1 \end{pmatrix} \\
   &= \begin{pmatrix} a & a + b \\ c & c + d \end{pmatrix}
   \end{pmatrix}
   $$

---

#### Step 2. Equate Corresponding Entries to Find Conditions on $a, b, c, d$

Two $2 \times 2$ matrices are equal if and only if all four corresponding entries are equal:

$$
\begin{pmatrix} a + c & b + d \\ c & d \end{pmatrix} = \begin{pmatrix} a & a + b \\ c & c + d \end{pmatrix}
$$

Compare each entry position:
- **Entry $(1, 1)$:**
  $$
  a + c = a \implies c = 0
  $$
- **Entry $(1, 2)$:**
  $$
  b + d = a + b \implies d = a
  $$
- **Entry $(2, 1)$:**
  $$
  c = c \quad (\text{satisfied identically for all } c)
  $$
- **Entry $(2, 2)$:**
  $$
  d = c + d \implies c = 0
  $$

Notice that the entry $b$ cancels out completely from $(1, 2)$ and does not appear in any other equation, meaning **$b$ can be any arbitrary scalar**.

**Necessary and Sufficient Conditions:**
1. $c = 0$ (the lower-left entry must be zero)
2. $a = d$ (the two main diagonal entries must be equal)
3. $b$ is arbitrary (no restriction on the upper-right entry)

---

#### Step 3. Describe the General Form of All Such Matrices $B$

Substituting $c = 0$ and $d = a$ into $B$ gives the general form of every matrix that commutes with $A$:

$$
B = \begin{pmatrix} a & b \\ 0 & a \end{pmatrix}, \qquad a, b \in \mathbb{R}
$$

*(Equivalently, splitting into a linear combination of the identity matrix $I$ and the nilpotent matrix $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$:)*

$$
B = a \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + b \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} = aI + bN
$$

**Structural Interpretation:**
- Every matrix commuting with $A$ is an **upper-triangular Toeplitz matrix** (constant along diagonals, with $0$ below the main diagonal).
- Geometrically and algebraically, the set of all matrices commuting with $A$ (the **centralizer** of $A$) forms a **$2$-dimensional vector subspace** of $M_2(\mathbb{R})$ spanned by $I$ and $N = A - I$, consisting precisely of all polynomials in $A$ (since $p(A) = c_0 I + c_1 A$ covers every matrix of the form $aI + bN$ because $N^2 = O$).

---

#### Step 4. Direct Verification

Check $AB$ and $BA$ for $B = \begin{pmatrix} a & b \\ 0 & a \end{pmatrix}$:

$$
\begin{aligned}
AB &= \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} a & b \\ 0 & a \end{pmatrix} = \begin{pmatrix} a & a + b \\ 0 & a \end{pmatrix} \\
BA &= \begin{pmatrix} a & b \\ 0 & a \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} a & a + b \\ 0 & a \end{pmatrix}
\end{aligned}
$$

Since $AB = BA$ for all choices of $a$ and $b$, the characterization is confirmed.