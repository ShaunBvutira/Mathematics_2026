### Exercise 11. An $n$-th Root

#### Question

Compute

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

---

### Solution

#### Step 1. Factor Out the Fastest-Growing Exponential Term

Inside the $n$-th root, we have a sum of two exponential terms: $5^n$ and $2^n$. Factor out $5^n$ from the expression under the radical:

$$
5^n + 2^n = 5^n \left(1 + \frac{2^n}{5^n}\right) = 5^n \left(1 + \left(\frac{2}{5}\right)^n\right)
$$

---

#### Step 2. Apply the $n$-th Root Property and Evaluate the Limit

Using the radical rule $\sqrt[n]{a \cdot b} = \sqrt[n]{a}\,\sqrt[n]{b}$ for positive real numbers $a, b > 0$, simplify the $n$-th root:

$$
\begin{aligned}
\sqrt[n]{5^n + 2^n}
&= \sqrt[n]{5^n \left(1 + \left(\frac{2}{5}\right)^n\right)} \\[6pt]
&= \sqrt[n]{5^n} \cdot \sqrt[n]{1 + \left(\frac{2}{5}\right)^n} \\[6pt]
&= 5 \cdot \left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}}
\end{aligned}
$$

Now take the limit as $n \to \infty$:

1. Because the base satisfies $\left|\frac{2}{5}\right| = 0.4 < 1$, the geometric sequence vanishes:
   $$
   \lim_{n \to \infty} \left(\frac{2}{5}\right)^n = 0
   $$
2. Therefore, the base inside the $n$-th root approaches $1$:
   $$
   \lim_{n \to \infty} \left(1 + \left(\frac{2}{5}\right)^n\right) = 1 + 0 = 1
   $$
3. Meanwhile, the exponent $\frac{1}{n} \to 0$ as $n \to \infty$. Since $1^0 = 1$ is **not** an indeterminate form (the base approaches $1$ strictly while the exponent approaches $0$), we obtain:
   $$
   \lim_{n \to \infty} \left(1 + \left(\frac{2}{5}\right)^n\right)^{\frac{1}{n}} = 1^0 = 1
   $$

Multiplying by the constant factor $5$ gives the final limit:

$$
\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5 \cdot 1 = 5
$$

*(Alternative confirmation via the Squeeze Theorem: For all $n \ge 1$, $5^n < 5^n + 2^n < 5^n + 5^n = 2 \cdot 5^n$. Taking $n$-th roots gives $5 < \sqrt[n]{5^n + 2^n} < 5\sqrt[n]{2}$. Since $\lim_{n \to \infty} 5\sqrt[n]{2} = 5 \cdot 1 = 5$, the Squeeze Theorem immediately yields $\lim_{n \to \infty} \sqrt[n]{5^n + 2^n} = 5$.)*

---

#### Step 3. Which Term Dominates?

The term **$5^n$ dominates** $2^n$ completely as $n \to \infty$.

- Comparing their relative size shows that the ratio of the smaller term to the larger term decays exponentially to zero:
  $$
  \frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n \xrightarrow{n \to \infty} 0
  $$
- Even though $2^n \to \infty$ on its own, it grows exponentially slower than $5^n$. For large $n$, $2^n$ becomes a negligible perturbation added to $5^n$ (for example, at $n = 10$, $5^{10} = 9{,}765{,}625$ while $2^{10} = 1{,}024$, so $\sqrt[10]{5^{10} + 2^{10}} \approx 5.00005$). Taking the $n$-th root strips away the exponent $n$ from the dominant base $5$, leaving the limit equal to **$5$**.

---

#### Step 4. Why the Transformation Looks Different from a Quotient of Polynomials

Although both techniques rely on **factoring out the dominant (fastest-growing) term**, the algebraic mechanics differ in three key ways:

| Aspect | Quotient of Polynomials (e.g., $\dfrac{3n^2 + 5n}{2n^2 - 1}$) | $n$-th Root of Exponential Sum ($\sqrt[n]{5^n + 2^n}$) |
| :--- | :--- | :--- |
| **Type of growth** | **Power growth** ($n^k$): terms differ by powers of the variable $n$. | **Exponential growth** ($a^n$): $n$ sits in the exponent, and terms differ by their constant base $a$. |
| **Dominant term factored out** | Factor out the **highest power of $n$** (e.g., $n^2$) from numerator and denominator. | Factor out the **exponential with the largest base** ($5^n$) inside the radical. |
| **How the dominant factor simplifies** | $n^2$ cancels algebraically between numerator and denominator ($\dfrac{n^2}{n^2} = 1$), leaving ratios of powers $\dfrac{1}{n^k} \to 0$. | There is no denominator to cancel against; instead, the **$n$-th root cancels the exponent $n$** via $\sqrt[n]{5^n} = 5$, turning the dominant term into a constant outside the root while the remaining root $\sqrt[n]{1 + (2/5)^n} \to 1$. |
