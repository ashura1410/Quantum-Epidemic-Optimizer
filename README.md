# Quantum-Enhanced Epidemic Containment Optimizer (QAOA)

A Python project using **IBM Qiskit** and **NetworkX** to figure out the best districts to vaccinate when supply is limited during an outbreak.

## Why I built this
When vaccine doses are limited, deciding which connected hubs to protect first gets hard to calculate quickly. Here, I modeled an 8-district city network, turned the vaccine budget and spread risk into a QUBO problem, and solved it with QAOA to see if it flattens the outbreak curve better than picking districts at random.

## Results

### Epidemic Curve (30-Day Simulation)
![Epidemic Curve](download%20(1).png)

### District Contact Network
![Contact Network](download.png)

## What the code does
1. **Network setup:** Builds an 8-district Barabasi-Albert graph in NetworkX with weighted edges representing transmission risk.
2. **QUBO & constraint:** Assigns a binary variable to each district (1 = vaccinate, 0 = skip) and sets a hard limit of 3 vaccine batches.
3. **QAOA run:** Uses Qiskit's `QAOA` with `StatevectorSampler` and `COBYLA` (`reps=2`) to pick the 3 districts that cut the most high-risk links.
4. **Comparison:** Averages 50 simulated 30-day outbreaks to compare no vaccines, 3 random hubs, and the 3 hubs picked by QAOA.

## Tools used
- Python 3
- IBM Qiskit (`qiskit`, `qiskit-algorithms`, `qiskit-optimization`, `qiskit-aer`)
- NetworkX, NumPy, Matplotlib
- Google Colab

## Running it
Open [`Quantum_Epidemic_Optimizer.ipynb`](Quantum_Epidemic_Optimizer.ipynb) in Google Colab or Jupyter Notebook, install the packages:

```bash
pip install qiskit qiskit-algorithms qiskit-optimization qiskit-aer networkx matplotlib scipy
