# Grover's Search Algorithm Using Qiskit

A quantum computing project implementing Grover's Search Algorithm using Qiskit and Qiskit Aer. The project demonstrates quantum search through amplitude amplification and extends the implementation to a 2×2 Binary Sudoku constraint-satisfaction problem.

## Project Overview

Grover's Search Algorithm is a quantum search algorithm designed to find a target item in an unstructured search space.

This project implements the algorithm using a four-qubit quantum circuit and simulates its execution using Qiskit Aer.

The project also explores how Grover's algorithm can identify valid configurations in a simplified 2×2 Binary Sudoku problem.

## Objectives

- Understand quantum superposition and quantum measurement.
- Implement a phase oracle to mark a target state.
- Implement the Grover diffuser for amplitude amplification.
- Execute Grover's algorithm using a quantum simulator.
- Analyze the effect of Grover iteration counts on success probability.
- Apply Grover search to a simplified Binary Sudoku problem.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Pandas
- Google Colab

## Quantum Concepts

### 1. Quantum Superposition

Hadamard gates are applied to four qubits to create an equal superposition of 16 possible computational basis states.

### 2. Phase Oracle

The oracle marks the target state `1011` by reversing the sign of its amplitude.

### 3. Grover Diffuser

The diffuser performs inversion about the mean, amplifying the probability amplitude of the marked state.

### 4. Amplitude Amplification

The oracle and diffuser are repeatedly applied to increase the probability of measuring the target state.

### 5. Measurement

The quantum circuit is measured using Qiskit Aer to obtain a probability distribution over possible outcomes.

## Implementation

### Experiment 1: Grover Search

- Number of qubits: 4
- Search space: 16 states
- Target state: `1011`
- Number of optimal Grover iterations: 3
- Simulation shots: 10,000

The experiment compares success probabilities across different iteration counts, demonstrating amplitude amplification and overshooting.

### Experiment 2: 2×2 Binary Sudoku

The project extends Grover search to a simplified binary Sudoku problem.

The grid contains four binary variables. Each row and column must contain one zero and one one.

The two valid configurations are:

Solution 1:

```text
0 1
1 0
```

Solution 2:

```text
1 0
0 1
```

The corresponding four-bit states are:

- `0110`
- `1001`

A multi-target phase oracle marks both valid configurations. Two Grover iterations are used to amplify their measurement probabilities.

## Experimental Results

### Grover Search

The simulation demonstrates that the probability of measuring the target state increases as Grover iterations are applied, reaches a maximum near the optimal iteration count, and decreases when the algorithm is over-iterated.

### Binary Sudoku

In a simulation with 10,000 shots, the measured results were:

| State | Occurrences |
|---|---:|
| 0110 | 4,762 |
| 1001 | 4,712 |
| Invalid states combined | 526 |

Combined success probability: **94.74%**

The two valid Sudoku configurations dominate the measurement distribution.

## How to Run

1. Open the project notebook in Google Colab.
2. Install the required libraries:

```python
!pip install qiskit qiskit-aer numpy matplotlib pandas pylatexenc
```

3. Run the notebook cells sequentially.
4. Observe the circuit diagrams, measurement histograms, and iteration comparison graph.

## Limitations

- The project uses a classical quantum-circuit simulator rather than physical quantum hardware.
- Simulation results do not demonstrate a real-world quantum speedup.
- Multi-controlled gates can become expensive as circuit size increases.
- The Binary Sudoku implementation uses a direct multi-target phase oracle rather than a full XOR-clause ancilla construction.
- The project demonstrates a simplified 2×2 binary Sudoku, not a standard 9×9 Sudoku puzzle.

## Conclusion

This project demonstrates the implementation and simulation of Grover's Search Algorithm using Qiskit.

The experiments illustrate quantum superposition, phase marking, amplitude amplification, measurement, and the importance of selecting an appropriate number of Grover iterations.

The Binary Sudoku extension demonstrates how quantum search can be applied to a simplified constraint-satisfaction problem.

## Future Scope

- Implement the Sudoku oracle using XOR constraints and ancilla qubits.
- Explore noisy quantum-circuit simulations.
- Evaluate circuit depth and gate counts.
- Test the implementation on available quantum hardware.
- Explore larger constraint-satisfaction problems.

## Repository Contents

```text
grover-search-qiskit/
│
├── README.md
└── Grover_Search_Algorithm.ipynb
```

## AI Assistance Acknowledgement

AI assistance was used for conceptual explanations, implementation guidance, debugging, and documentation support. The project was executed and tested in Google Colab, and the implementation and results were reviewed during development.

## Author

Ananya S Poojary

GitHub: https://github.com/ananyaspoojary21-blip
