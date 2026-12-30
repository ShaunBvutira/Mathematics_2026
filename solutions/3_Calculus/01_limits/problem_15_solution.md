### Exercise 15. Observation Versus Proof

#### Question

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

---

### Part 1. Chosen Sequence: $a_n = \frac{2n + 1}{n}$

We choose the sequence:

$$a_n = \frac{2n + 1}{n} = 2 + \frac{1}{n}, \qquad n \in \{1, 2, 3, \dots\}$$

#### 1. Numerical Table for Increasingly Large $n$

| $n$ | $a_n = \dfrac{2n + 1}{n}$ | Decimal Value | Distance from $2$ ($\lvert a_n - 2 \rvert$) |
| :---: | :---: | :---: | :---: |
| $1$ | $\dfrac{3}{1}$ | $3.0000$ | $1.0000$ |
| $2$ | $\dfrac{5}{2}$ | $2.5000$ | $0.5000$ |
| $4$ | $\dfrac{9}{4}$ | $2.2500$ | $0.2500$ |
| $10$ | $\dfrac{21}{10}$ | $2.1000$ | $0.1000$ |
| $100$ | $\dfrac{201}{100}$ | $2.0100$ | $0.0100$ |
| $1{,}000$ | $\dfrac{2001}{1000}$ | $2.0010$ | $0.0010$ |

- **Observation:** As $n$ grows larger, the terms $a_n$ strictly decrease and settle closer and closer to **$2$**.

#### 2. Sketch of the Sequence $a_n = 2 + \frac{1}{n}$

```text
  a_n
   ^
3.0+  *  (1, 3.0)
   |
2.5+     *  (2, 2.5)
   |
2.2+        *  (4, 2.25)
   |
2.0+- - - - - - * - - - * - - - * - - - - - -> Horizontal limit line L = 2
   |           10      100    1000
   |
   +--+--+--+---+-------+-------+------------> n
      1  2  4   10     100    1000
