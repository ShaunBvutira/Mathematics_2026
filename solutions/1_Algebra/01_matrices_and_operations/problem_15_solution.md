### Exercise 15. Associativity of Multiplication and Different Calculation Paths

#### Question

Given

$$
A = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & 0 \\ 2 & 1 \\ -1 & 3 \end{pmatrix}, \qquad C = \begin{pmatrix} 2 & 1 \\ 0 & -1 \end{pmatrix}.
$$

Compute $(AB)C$ and $A(BC)$. Compare the results and the number of intermediate operations. Explain what associativity of matrix multiplication means in this example.

---

### Solution

#### Step 1. Check Matrix Dimensions

Verify that both parenthesizations are defined and yield the same output shape:
- $A$ has size $2 \times 3$.
- $B$ has size $3 \times 2$.
- $C$ has size $2 \times 2$.

Both $(AB)C$ and $A(BC)$ produce a final matrix of size **$2 \times 2$**.

---

#### Step 2. Compute $(AB)C$ (Left-to-Right Grouping)

1. **First compute $AB$ (size $(2 \times 3)(3 \times 2) = 2 \times 2$):**
   $$
   \begin{aligned}
   AB
   &= \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 2 & 1 \\ -1 & 3 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   1(1) + 2(2) + 0(-1) & 1(0) + 2(1) + 0(3) \\
   0(1) + 1(2) + 1(-1) & 0(0) + 1(1) + 1(3)
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   1 + 4 + 0 & 0 + 2 + 0 \\
   0 + 2 - 1 & 0 + 1 + 3
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 5 & 2 \\ 1 & 4 \end{pmatrix}
   \end{aligned}
   $$

2. **Now multiply $(AB)$ by $C$ (size $(2 \times 2)(2 \times 2) = 2 \times 2$):**
   $$
   \begin{aligned}
   (AB)C
   &= \begin{pmatrix} 5 & 2 \\ 1 & 4 \end{pmatrix} \begin{pmatrix} 2 & 1 \\ 0 & -1 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   5(2) + 2(0) & 5(1) + 2(-1) \\
   1(2) + 4(0) & 1(1) + 4(-1)
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   10 + 0 & 5 - 2 \\
   2 + 0 & 1 - 4
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 10 & 3 \\ 2 & -3 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 3. Compute $A(BC)$ (Right-to-Left Grouping)

1. **First compute $BC$ (size $(3 \times 2)(2 \times 2) = 3 \times 2$):**
   $$
   \begin{aligned}
   BC
   &= \begin{pmatrix} 1 & 0 \\ 2 & 1 \\ -1 & 3 \end{pmatrix} \begin{pmatrix} 2 & 1 \\ 0 & -1 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   1(2) + 0(0) & 1(1) + 0(-1) \\
   2(2) + 1(0) & 2(1) + 1(-1) \\
   -1(2) + 3(0) & -1(1) + 3(-1)
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   2 + 0 & 1 + 0 \\
   4 + 0 & 2 - 1 \\
   -2 + 0 & -1 - 3
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 2 & 1 \\ 4 & 1 \\ -2 & -4 \end{pmatrix}
   \end{aligned}
   $$

2. **Now multiply $A$ by $(BC)$ (size $(2 \times 3)(3 \times 2) = 2 \times 2$):**
   $$
   \begin{aligned}
   A(BC)
   &= \begin{pmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \end{pmatrix} \begin{pmatrix} 2 & 1 \\ 4 & 1 \\ -2 & -4 \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   1(2) + 2(4) + 0(-2) & 1(1) + 2(1) + 0(-4) \\
   0(2) + 1(4) + 1(-2) & 0(1) + 1(1) + 1(-4)
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix}
   2 + 8 + 0 & 1 + 2 + 0 \\
   0 + 4 - 2 & 0 + 1 - 4
   \end{pmatrix} \\[6pt]
   &= \begin{pmatrix} 10 & 3 \\ 2 & -3 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 4. Compare the Results and the Number of Intermediate Operations

1. **Equality of Final Results:**
   Both calculation paths produce the exact same matrix:

   $$
   (AB)C = A(BC) = \begin{pmatrix} 10 & 3 \\ 2 & -3 \end{pmatrix}
   $$

2. **Comparison of Arithmetic Operation Counts:**
   Recall that multiplying an $m \times k$ matrix by a $k \times n$ matrix requires $m \cdot k \cdot n$ scalar multiplications and $m \cdot (k - 1) \cdot n$ scalar additions (yielding $m \cdot n$ intermediate matrix entries).

   | Calculation Path | Step 1 Multiplication | Step 2 Multiplication | Total Scalar Multiplications | Total Scalar Additions | Total Operations |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | **$(AB)C$** | $(2 \times 3)(3 \times 2) \to 2 \times 2$<br>$2 \cdot 3 \cdot 2 = 12$ mults<br>$2 \cdot 2 \cdot 2 = 8$ adds | $(2 \times 2)(2 \times 2) \to 2 \times 2$<br>$2 \cdot 2 \cdot 2 = 8$ mults<br>$2 \cdot 1 \cdot 2 = 4$ adds | **$12 + 8 = 20$** | **$8 + 4 = 12$** | **$32$** |
   | **$A(BC)$** | $(3 \times 2)(2 \times 2) \to 3 \times 2$<br>$3 \cdot 2 \cdot 2 = 12$ mults<br>$3 \cdot 1 \cdot 2 = 6$ adds | $(2 \times 3)(3 \times 2) \to 2 \times 2$<br>$2 \cdot 3 \cdot 2 = 12$ mults<br>$2 \cdot 2 \cdot 2 = 8$ adds | **$12 + 12 = 24$** | **$6 + 8 = 14$** | **$38$** |

   - **Why $(AB)C$ is more efficient:** Computing $AB$ first immediately compresses the $3$-dimensional middle index down to a compact $2 \times 2$ intermediate matrix ($4$ entries), so the second multiplication is only $(2 \times 2)(2 \times 2)$. By contrast, computing $BC$ first creates a larger $3 \times 2$ intermediate matrix ($6$ entries), requiring $4$ extra multiplications and $2$ extra additions ($6$ more scalar operations overall).

---

#### Step 5. Meaning of Associativity in This Example

1. **Algebraic and Computational Meaning:**
   Although matrix multiplication is **not commutative** ($AB \neq BA$ in general—here $AB$ is $2 \times 2$ while $BA$ is $3 \times 3$), it is **associative**: as long as the left-to-right order $A, B, C$ is preserved, grouping adjacent pairs in any order yields the identical product $(AB)C = A(BC)$. Because the result is guaranteed to be identical, we are free to choose the parenthesization that minimizes intermediate matrix sizes and arithmetic cost (here, choosing $(AB)C$ over $A(BC)$).

2. **Geometric / Linear-Transformation Meaning:**
   Viewed as linear maps between Euclidean spaces:
   - $C: \mathbb{R}^2 \to \mathbb{R}^2$
   - $B: \mathbb{R}^2 \to \mathbb{R}^3$
   - $A: \mathbb{R}^3 \to \mathbb{R}^2$

   Applying the composite transformation $A \circ (B \circ C)$ (first mapping $\mathbb{R}^2 \to \mathbb{R}^2$ via $C$, then $\mathbb{R}^2 \to \mathbb{R}^3$ via $B$, and finally projecting $\mathbb{R}^3 \to \mathbb{R}^2$ via $A$) produces the exact same linear mapping from $\mathbb{R}^2$ to $\mathbb{R}^2$ as $(A \circ B) \circ C$. Function composition is inherently associative, and matrix multiplication inherits that property directly.