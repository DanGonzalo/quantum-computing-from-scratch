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

## Experiment 02 — Quantum Gates & Interference

This experiment explores Pauli gates, quantum phase
and quantum interference.

### Methodology

- Initialize a single qubit in state |0⟩.
- Apply X, Y, Z, HH and HZH circuits.
- Simulate 1,000 measurements per circuit.
- Analyze and visualize the results.

### Experimental Results

| Circuit | State 0 | State 1 |
|---------|--------:|--------:|
| Pauli-X | 0       | 1000    |
| Pauli-Y | 0       | 1000    |
| Pauli-Z | 1000    | 0       |
| HH      | 1000    | 0       |
| HZH     | 0       | 1000    |

![Quantum Gates and Interference](figures/quantum_gates_interference.png)

### Conclusion

Quantum interference allows relative phase differences
to influence measurement outcomes.

- HH = I
- HZH = X

All 5,000 measurements were simulated using Qiskit Aer,
without physical quantum hardware.

[Explore the notebook](notebooks/02_quantum_gates.ipynb)

## Experiment 03 — Quantum Entanglement & Bell States

This experiment explores quantum entanglement
using two qubits, a Hadamard gate and a CNOT gate.

### Methodology

- Initialize two qubits in state |00⟩.
- Apply a Hadamard gate to the first qubit.
- Apply a CNOT gate to create a Bell state.
- Perform 10,000 simulated measurements in the Z basis.
- Perform 10,000 simulated measurements in the X basis.
- Compare and visualize the results.

### Experimental Results

| Outcome | Z basis | X basis | Expected probability |
|---------|---------|---------|----------------------|
| 00 | 4974 | 4891 | 50% |
| 01 | 0 | 0 | 0% |
| 10 | 0 | 0 | 0% |
| 11 | 5026 | 5109 | 50% |
| Total | 10000 | 10000 | 100% |

![Quantum Entanglement](figures/quantum_entanglement.png)

### Key Findings

- 20,000 simulated circuit executions.
- 100% matching outcomes in both measurement bases.
- No mismatched outcomes (01 or 10).
- Observed probabilities are consistent with theory.

### Conclusion

The results demonstrate the expected correlations
of a Bell state in two complementary measurement bases.

These correlations support entanglement under
trusted quantum measurement assumptions.

This experiment was performed using Qiskit Aer,
not a physical quantum processor.

Results may vary between executions.

[View Experiment Notebook](notebooks/03_quantum_entanglement.ipynb)

---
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
- [x] Quantum gates
- [x] Quantum phase
- [x] Quantum interference
- [x] Quantum entanglement
- [x] Bell states
- [ ] Quantum algorithms
- [ ] Quantum Machine Learning

## Author

Daniel Gonzalo

Exploring Data Analytics, Artificial Intelligence
and Quantum Computing through hands-on projects.

---

Learning by building. Building by experimenting.
