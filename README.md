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
## Experiment 04 — Deutsch-Jozsa Algorithm

This experiment explores a fundamental quantum algorithm
designed to distinguish constant and balanced functions.

### Objective

Demonstrate the theoretical quantum query advantage
using the Deutsch-Jozsa algorithm.

### Methodology

- Initialize two input qubits and one auxiliary qubit.
- Apply Pauli-X and Hadamard gates.
- Implement a constant oracle.
- Implement a balanced XOR oracle using CNOT gates.
- Apply quantum interference and measure the input qubits.
- Simulate 1,000 shots per circuit using Qiskit Aer.

### Experimental Results

| Oracle | State | Measurements | Accuracy |
|---|---|---:|---:|
| Constant | 00 | 1000 | 100% |
| Balanced | 11 | 1000 | 100% |

### Data Visualization

![Deutsch-Jozsa Algorithm](figures/deutsch_jozsa.png)

### Classical vs Quantum

For two input bits:

- Classical deterministic algorithm: up to 3 queries.
- Quantum algorithm: 1 oracle query.

### Conclusion

The Deutsch-Jozsa algorithm successfully distinguished
both tested functions with 100% accuracy in simulation.

This experiment illustrates how quantum superposition
and interference can reduce the number of oracle queries.

The query advantage does not necessarily imply
a real-world execution time advantage.

All results were obtained using an ideal quantum
simulator, not a physical quantum processor.

[View Experiment Notebook](notebooks/04_deutsch_jozsa.ipynb)

---
## Experiment 05 — Quantum Machine Learning

### Objective

Build and train a hybrid quantum-classical
model for binary classification using Python,
Qiskit and SciPy.

### Methodology

- 100 synthetic data samples
- Two input features
- Two-qubit quantum circuit
- Ry rotation gates for data encoding
- CNOT gate
- Two trainable parameters
- COBYLA classical optimizer
- Mean Squared Error loss function
- 80% training / 20% testing split

### Experimental Results

| Metric | Result |
|---|---:|
| Initial training accuracy | 48.75% |
| Final training accuracy | 95.00% |
| Test accuracy | 90.00% |
| Initial loss | 0.4033 |
| Final loss | 0.1563 |
| Loss reduction | 61.2% |

### Data Visualization

![Quantum Machine Learning](figures/quantum_machine_learning.png)

### Conclusion

The hybrid quantum-classical model successfully
learned a nonlinear binary classification task.

Training accuracy improved from 48.75% to 95%,
while test accuracy reached 90%.

This experiment was performed using an ideal
quantum statevector simulation and synthetic data,
with only 20 test samples.

These results do not demonstrate a quantum
advantage over classical machine learning.

[View Experiment Notebook](notebooks/05_quantum_machine_learning.ipynb)

---
## Experiment 06 — Grover's Algorithm

### Objective

Implement Grover's quantum search algorithm to identify
a target state among eight possible quantum states.

### Methodology

- Initialize a three-qubit quantum circuit.
- Create a uniform superposition using Hadamard gates.
- Build a quantum oracle targeting the state |110>.
- Implement the Grover diffusion operator.
- Apply two Grover iterations.
- Simulate 10,000 measurements using Qiskit Aer.
- Visualize and analyze the results.

### Results

| Stage | Success Probability |
|---|---:|
| Initial superposition | 12.50% |
| First Grover iteration | 78.125% |
| Second Grover iteration | 94.53% |
| Simulated measurements | 94.57% |

The target state was measured 9,457 times
out of 10,000 simulated shots.

![Grover Algorithm](figures/grover_algorithm.png)

### Key Concepts

- Quantum search
- Quantum oracle
- Phase inversion
- Amplitude amplification
- Quantum diffusion
- Quantum query complexity

### Conclusion

Grover's algorithm increased the probability of finding
the target state from 12.50% to 94.53% after two iterations.

The simulated success rate of 94.57% closely matches
the theoretical prediction.

Grover's algorithm provides a quadratic query advantage
for unstructured search under the oracle model.

This experiment was performed using an ideal quantum
simulator, not a physical quantum processor.

The results do not demonstrate a real-world
execution time advantage.

[View Experiment Notebook](notebooks/06_grover_algorithm.ipynb)

---
## Experiment 07 — Quantum Teleportation

### Objective

Transfer a quantum state from Alice to Bob using
quantum entanglement and classical communication.

### Methodology

- Prepare an arbitrary single-qubit state.
- Create an entangled Bell pair.
- Perform Alice's quantum measurements.
- Apply conditional X and Z corrections to Bob's qubit.
- Simulate the protocol using Qiskit Aer.
- Calculate quantum state fidelity.

### Results

| Metric | Value |
|---|---:|
| Qubits | 3 |
| Classical bits | 2 |
| Simulation shots | 10,000 |
| Teleportation fidelity | 100.00% |

### Visualization

![Quantum Teleportation](figures/quantum_teleportation.png)

### Conclusion

The experiment successfully reproduced the original
quantum state on Bob's qubit, preserving its
amplitudes and relative phase.

Quantum teleportation transfers quantum information,
not physical matter, and requires classical communication.

The experiment was performed using an ideal quantum
simulator without noise, not a physical quantum processor.

[View Experiment Notebook](notebooks/07_quantum_teleportation.ipynb)

---
## Experiment 08 — Quantum Fourier Transform (QFT)

### Objective

Implement the Quantum Fourier Transform manually using
quantum gates, analyze complex amplitudes and phase
distribution, and reconstruct the original quantum state
using the inverse QFT.

### Methodology

- Prepare a three-qubit quantum state |001>.
- Construct the QFT using Hadamard, Controlled Phase
  and SWAP gates.
- Analyze quantum probabilities and complex amplitudes.
- Compare quantum results with NumPy's normalized
  inverse Fourier transform.
- Apply the inverse Quantum Fourier Transform.
- Calculate state reconstruction fidelity.
- Validate all eight computational basis states.

### Experimental Results

| Metric | Result |
|---|---:|
| Number of qubits | 3 |
| Quantum basis states | 8 |
| Hadamard gates | 3 |
| Controlled Phase gates | 3 |
| SWAP gates | 1 |
| Probability per state after QFT | 12.50% |
| Amplitude magnitude | 0.3536 |
| Phase increment | 45° |
| Mathematical validation | True |
| Basis states validated | 8/8 |
| Reconstruction fidelity | 100.00% |

### State Reconstruction

![Quantum Fourier Transform](figures/quantum_fourier_transform.png)

### Quantum Phase Distribution

![Quantum Phase Distribution](figures/quantum_fourier_phases.png)

### Conclusion

The manually implemented Quantum Fourier Transform
successfully matched the mathematical Fourier transform
for all eight computational basis states within
numerical precision.

The inverse QFT recovered the original quantum state
with 100% fidelity to the reported precision.

This experiment demonstrates quantum phase encoding,
unitary transformations and quantum reversibility.

All results were obtained using ideal statevector
simulation, without hardware noise.

These results do not demonstrate a practical
quantum computational advantage.

[View Experiment Notebook](notebooks/08_quantum_fourier_transform.ipynb)

---


## Installation

```bash
pip install -r requirements.txt
```

Open the notebook in Jupyter or Visual Studio Code
and execute all cells in order.

## Learning Roadmap

### Phase 1 — Quantum Computing Fundamentals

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
- [x] Quantum algorithms
- [x] Quantum Machine Learning

### Phase 2 — Advanced Quantum Computing & Applications

- [x] Grover's Search Algorithm
- [x] Quantum Teleportation
- [x] Quantum Fourier Transform
- [ ] Classical vs Quantum Machine Learning
- [ ] Quantum Optimization (QAOA)
- [ ] Real Quantum Hardware

## Author

Daniel Gonzalo

Exploring Data Analytics, Artificial Intelligence
and Quantum Computing through hands-on projects.

---

Learning by building. Building by experimenting.
