### Problem 10. A Cable Through Water and Land

#### Question

Point $A$ lies on one bank of a river of width $100\text{ m}$, and point $B$ lies on the other bank, $500\text{ m}$ along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

---

### Solution

#### Step 1. Set Up the Geometry and Derive the Underwater and Land Cable Lengths

Let $O$ be the point on the opposite bank directly across from $A$ (so $AO = 100\text{ m}$ and $OB = 500\text{ m}$, with $\angle AOB = 90^\circ$). Let $P$ be the landing point on the opposite bank where the cable comes out of the water, located at a distance $x$ (in meters) from $O$ toward $B$:

```text
  Opposite Bank:   O <-------- x --------> P <----------- (500 - x) -----------> B
                   |                     /
                   |                   /
            100 m  |                 /  Underwater length:
          (River)  |               /    L_water(x) = sqrt(100^2 + x^2)
                   |             /
                   |           /
  Starting Bank:   A ---------+