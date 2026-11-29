# ⚛️ Quantum Computing From Scratch

A hands-on learning journey into quantum computing
using Python, Qiskit and Jupyter Notebook.

## Project Overview

This project explores the fundamental principles of
quantum computing through practical experiments,
statistical analysis and data visualization.

## Technologies

- Python 3.12
- Qiskit 2.6.2
- Qiskit Aer
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Experiment 01 — Quantum Superposition

The first experiment explores the behavior of a
single qubit using the Hadamard gate.

### Methodology

1. Initialize a single qubit.
2. Apply the Hadamard gate.
3. Measure the quantum state.
4. Simulate 1,000 circuit executions.
5. Analyze and visualize the results.

### Experimental Results

| State | Measurements | Observed probability | Expected probability |
|-------|-------------:|---------------------:|---------------------:|
| 0     | 503          | 50.3%                | 50%                  |
| 1     | 497          | 49.7%                | 50%                  |

![Quantum Superposition](figures/quantum_superposition.png)

### Conclusion

The observed distribution is consistent with the
theoretical probabilities of quantum superposition.

Small deviations from the expected 50/50 distribution
are normal due to statistical sampling.

This experiment was performed using a quantum simulator,
not a physical quantum processor.

Results may vary between executions.

## Installation

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter or Visual Studio Code
and execute all cells in order.

## Learning Roadmap

- [x] Quantum computing environment
- [x] First qubit
- [x] Hadamard gate
- [x] Quantum measurement
- [x] Quantum simulation
- [x] Data visualization
- [ ] Quantum gates
- [ ] Quantum entanglement
- [ ] Bell states
- [ ] Quantum algorithms
- [ ] Quantum Machine Learning

## Author

Daniel Gonzalo

Exploring Data Analytics, Artificial Intelligence
and Quantum Computing through hands-on projects.

---

Learning by building. Building by experimenting.
