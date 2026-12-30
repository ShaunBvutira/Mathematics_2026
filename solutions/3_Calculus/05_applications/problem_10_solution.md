### Problem 10. A Cable Through Water and Land (Completed Solution)

#### Question

Point $A$ lies on one bank of a river of width $100\;\mathrm{m}$, and point $B$ lies on the other bank, $500\;\mathrm{m}$ along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

---

### Solution

#### Step 1. Sketch and Definition of $x$

Let $O$ be the point on the opposite bank directly across the river from $A$, so the segment $AO$ is perpendicular to the riverbank and has length $100\;\mathrm{m}$. Let $P$ be the point on the opposite bank where the cable comes out of the water, and define:

- **$x$** — the distance along the opposite bank from $O$ toward $B$ to the landing point $P$ (in $\mathrm{m}$).

```text
          A  (Start on first bank)
          |\
          | \
   100 m  |  \  Underwater: sqrt(10000 + x^2)   [cost: 2 per m]
          |   \
  --------+----*--------------------------*--------->  Opposite bank
          O    P                          B  (Destination)
          |<x->|<------- 500 - x -------->|
          |<----------- 500 m ----------->|
                   Land: 500 - x   [cost: 1 per m]
