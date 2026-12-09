### Exercise 15. Observation Versus Proof

#### Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

---

### Solution

From the current problem set, we select:
- **Sequence (from Exercise 11):** $a_n = \sqrt[n]{5^n + 2^n}$ as $n \to \infty$ (analytical limit: $5$).
- **Function (from Exercise 14):** $f(x) = \dfrac{1 - \cos x}{x^2}$ as $x \to 0$ (analytical limit: $\dfrac{1}{2} = 0.5$).

---

#### Part 1. Numerical Observation and Sketch for the Sequence $a_n = \sqrt[n]{5^n + 2^n}$

1. **Table of Values for Increasingly Large $n$:**

   | $n$ | Exact Expression $\sqrt[n]{5^n + 2^n}$ | Decimal Approximation (to 8 decimal places) | Distance from Limit $\vert{}a_n - 5\vert{}$ |
   | :--- | :--- | :--- | :--- |
   | $1$ | $5 + 2$ | $7.00000000$ | $2.00000000$ |
   | $2$ | $\sqrt{25 + 4} = \sqrt{29}$ | $5.38516481$ | $0.38516481$ |
   | $5$ | $\sqrt[5]{3125 + 32} = \sqrt[5]{3157}$ | $5.01013837$ | $0.01013837$ |
   | $10$ | $\sqrt[10]{9{,}765{,}625 + 1024}$ | $5.00005243$ | $0.00005243$ |
   | $20$ | $\sqrt[20]{5^{20} + 2^{20}}$ | $5.00000001$ | $0.00000001$ |
   | $50$ | $\sqrt[50]{5^{50} + 2^{50}}$ | $5.00000000$ | $< 10^{-21}$ |

2. **Sketch of the Sequence Behavior ($a_n$ vs. $n$):**

   ```text
     a_n
      ^
    7 + * (1, 7)
      |
    6 +
      |    * (2, 5.39)
    5 + - - - - * - - * - - * - - * - - - - - -> Horizontal asymptote: L = 5
      |      (5, 5.01)  (10)  (20)  (50)
    4 +
      |
      +----+----+----+----+----+----+---------> n
           1    2    5   10   20   50
