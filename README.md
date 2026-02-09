##  Law of Large Numbers (LLN)

### Mathematical Statement
For i.i.d. random variables with finite mean μ,

(1/n) ∑ X_i → μ as n → ∞

### Objective
Demonstrate convergence of the sample mean using simulation.

### Method
- Generate i.i.d. samples from N(0,1)
- Compute running (time) average
- Compare with theoretical mean

### Observation
- Large fluctuations for small n
- Variance decreases slowly
- Convergence rate is O(1/√n)

### Finance Interpretation
- Short-term averages are unreliable
- Long history reduces noise
- Overtrading increases variance

### Limitations
- Requires finite expectation
- Says nothing about distribution shape

### Extensions
- Strong vs weak LLN
- Heavy-tailed distributions
- Time averages vs ensemble averages
