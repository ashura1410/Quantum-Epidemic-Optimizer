# Quantum-Enhanced Epidemic Containment Optimizer (QAOA)

A hybrid quantum-classical pipeline built with **IBM Qiskit** and **NetworkX** to optimize constrained vaccine allocation across a multi-district contact network.

## Results
![Epidemic Curve](2_epidemic_curve.png)

* **Problem:** Allocating limited vaccine batches across connected hubs is an NP-hard graph optimization problem.
* **Quantum Solution:** Formulated transmission risk and budget limits as a Quadratic Unconstrained Binary Optimization (QUBO) problem and solved via QAOA.
* **Impact:** Reduced peak outbreak spread significantly faster than unguided or random resource allocation.
