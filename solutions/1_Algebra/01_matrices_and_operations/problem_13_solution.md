### Exercise 13. A Recurrence Written in Matrix Form

#### Question

Let

$$
F = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}.
$$

Compute $F^2$, $F^3$, $F^4$, and $F^5$. Compare the numbers obtained with the sequence

$$
0, 1, 1, 2, 3, 5, 8, \dots
$$

and describe the relationship you observe. Then compute

$$
F \begin{pmatrix} a \\ b \end{pmatrix}
$$

and explain how this multiplication performs one recurrence step: it creates the sum of two consecutive terms and keeps one of them for the next step.

---

### Solution

#### Step 1. Compute $F^2$, $F^3$, $F^4$, and $F^5$

1. **Compute $F^2 = F \cdot F$:**
   $$
   \begin{aligned}
   F^2
   &= \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \\
   &= \begin{pmatrix} 1 \cdot 1 + 1 \cdot 1 & 1 \cdot 1 + 1 \cdot 0 \\ 1 \cdot 1 + 0 \cdot 1 & 1 \cdot 1 + 0 \cdot 0 \end{pmatrix} \\
   &= \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}
   \end{aligned}
   $$

2. **Compute $F^3 = F^2 \cdot F$:**
   $$
   \begin{aligned}
   F^3
   &= \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \\
   &= \begin{pmatrix} 2 \cdot 1 + 1 \cdot 1 & 2 \cdot 1 + 1 \cdot 0 \\ 1 \cdot 1 + 1 \cdot 1 & 1 \cdot 1 + 1 \cdot 0 \end{pmatrix} \\
   &= \begin{pmatrix} 3 & 2 \\ 2 & 1 \end{pmatrix}
   \end{aligned}
   $$

3. **Compute $F^4 = F^3 \cdot F$:**
   $$
   \begin{aligned}
   F^4
   &= \begin{pmatrix} 3 & 2 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \\
   &= \begin{pmatrix} 3 \cdot 1 + 2 \cdot 1 & 3 \cdot 1 + 2 \cdot 0 \\ 2 \cdot 1 + 1 \cdot 1 & 2 \cdot 1 + 1 \cdot 0 \end{pmatrix} \\
   &= \begin{pmatrix} 5 & 3 \\ 3 & 2 \end{pmatrix}
   \end{aligned}
   $$

4. **Compute $F^5 = F^4 \cdot F$:**
   $$
   \begin{aligned}
   F^5
   &= \begin{pmatrix} 5 & 3 \\ 3 & 2 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \\
   &= \begin{pmatrix} 5 \cdot 1 + 3 \cdot 1 & 5 \cdot 1 + 3 \cdot 0 \\ 3 \cdot 1 + 2 \cdot 1 & 3 \cdot 1 + 2 \cdot 0 \end{pmatrix} \\
   &= \begin{pmatrix} 8 & 5 \\ 5 & 3 \end{pmatrix}
   \end{aligned}
   $$

---

#### Step 2. Compare with the Sequence $0, 1, 1, 2, 3, 5, 8, \dots$ and Describe the Relationship

Index the Fibonacci sequence starting at $f_0 = 0$:

$$
f_0 = 0, \quad f_1 = 1, \quad f_2 = 1, \quad f_3 = 2, \quad f_4 = 3, \quad f_5 = 5, \quad f_6 = 8, \dots
$$

where $f_{n+1} = f_n + f_{n-1}$ for $n \ge 1$. Comparing our computed matrix powers with these indexed terms:

$$
\begin{aligned}
F^1 &= \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} f_2 & f_1 \\ f_1 & f_0 \end{pmatrix} \\[6pt]
F^2 &= \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} f_3 & f_2 \\ f_2 & f_1 \end{pmatrix} \\[6pt]
F^3 &= \begin{pmatrix} 3 & 2 \\ 2 & 1 \end{pmatrix} = \begin{pmatrix} f_4 & f_3 \\ f_3 & f_2 \end{pmatrix} \\[6pt]
F^4 &= \begin{pmatrix} 5 & 3 \\ 3 & 2 \end{pmatrix} = \begin{pmatrix} f_5 & f_4 \\ f_4 & f_3 \end{pmatrix} \\[6pt]
F^5 &= \begin{pmatrix} 8 & 5 \\ 5 & 3 \end{pmatrix} = \begin{pmatrix} f_6 & f_5 \\ f_5 & f_4 \end{pmatrix}
\end{aligned}
$$

**Observed Relationship:**
For every integer $n \ge 1$, the $n$-th power of $F$ consists of three consecutive Fibonacci numbers arranged symmetrically:

$$
F^n = \begin{pmatrix} f_{n+1} & f_n \\ f_n & f_{n-1} \end{pmatrix}
$$

- The upper-left entry is $f_{n+1}$.
- Both off-diagonal entries equal $f_n$.
- The lower-right entry is $f_{n-1}$.

---

#### Step 3. Compute $F \begin{pmatrix} a \\ b \end{pmatrix}$ and Explain One Recurrence Step

Multiply the $2 \times 2$ matrix $F$ by the $2 \times 1$ column vector $\begin{pmatrix} a \\ b \end{pmatrix}$:

$$
\begin{aligned}
F \begin{pmatrix} a \\ b \end{pmatrix}
&= \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} \\
&= \begin{pmatrix} 1 \cdot a + 1 \cdot b \\ 1 \cdot a + 0 \cdot b \end{pmatrix} \\
&= \begin{pmatrix} a + b \\ a \end{pmatrix}
\end{aligned}
$$

**How This Multiplication Performs One Recurrence Step:**
Suppose the vector $\begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} f_n \\ f_{n-1} \end{pmatrix}$ stores two consecutive terms of the Fibonacci sequence (the current term $a = f_n$ on top and the previous term $b = f_{n-1}$ on the bottom):

1. **Top Row $\begin{pmatrix} 1 & 1 \end{pmatrix}$ — Creates the Next Term:**
   Taking the dot product $\begin{pmatrix} 1 & 1 \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = a + b$ adds the two consecutive terms together to produce the new Fibonacci number $f_{n+1} = f_n + f_{n-1}$, placing it into the top slot.
2. **Bottom Row $\begin{pmatrix} 1 & 0 \end{pmatrix}$ — Shifts and Retains the Previous Term:**
   Taking the dot product $\begin{pmatrix} 1 & 0 \end{pmatrix} \begin{pmatrix} a \\ b \end{pmatrix} = a$ discards the oldest term $b = f_{n-1}$ and shifts the current term $a = f_n$ down into the bottom slot so it is ready to be added in the next step:

   $$
   F \begin{pmatrix} f_n \\ f_{n-1} \end{pmatrix} = \begin{pmatrix} f_n + f_{n-1} \\ f_n \end{pmatrix} = \begin{pmatrix} f_{n+1} \\ f_n \end{pmatrix}
   $$

Repeating this multiplication $n$ times starting from $\begin{pmatrix} f_1 \\ f_0 \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$ advances the state vector $n$ steps forward along the sequence:

$$
F^n \begin{pmatrix} 1 \\ 0 \end{pmatrix} = \begin{pmatrix} f_{n+1} \\ f_n \end{pmatrix}
$$