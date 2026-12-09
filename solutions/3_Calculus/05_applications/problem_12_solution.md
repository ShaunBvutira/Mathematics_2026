### Problem 12. Complete Model and Computer Verification

#### Question

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300$ PLN/m each, while the side parallel to the wall costs $500$ PLN/m. The budget is $30{,}000$ PLN.

Build a model that maximizes the area of the room and prepare a complete analysis containing:
1. definition of variables and units,
2. mathematical model,
3. domain resulting from the problem statement,
4. computation of the derivative,
5. determination and verification of the optimum,
6. interpretation of the result,
7. graph of the objective function,
8. numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

---

### Part I. Complete Analytical Solution

#### 1. Definition of Variables and Units

Let the rectangular floor plan of the exhibition room be described by the following variables:

- **$x$** — length of each of the two walls **perpendicular** to the existing straight wall, measured in **meters ($\text{m}$)** (written simply as $\mathrm{m}$).
- **$y$** — length of the single wall **parallel** to the existing straight wall, measured in **meters ($\mathrm{m}$)**.
- **$C$** — total construction cost of the three new walls, measured in **Polish złoty ($\mathrm{PLN}$)**.
- **$A$** — floor area of the rectangular exhibition room, measured in **square meters ($\mathrm{m}^2$)**.

```text
          Existing Straight Wall (No construction cost)
  ===================================================================
       |                                                       |
       |                                                       |
     x |  (300 PLN/m)        Exhibition Room                   | x  (300 PLN/m)
       |                    Area A = x * y                     |
       |                                                       |
       +-------------------------------------------------------+
                                   y  (500 PLN/m)
