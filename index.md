# The Basic: Quantum Computing

This book is for people meeting quantum computing for the first time. We start with a single qubit and work up to circuits, entanglement, the algorithms of Grover and Shor, error correction, and finally quantum machine learning.

You don't need a physics background. If you can multiply a matrix by a vector and read a little Python, you're ready. When an idea gets hard, there's a hand-drawn picture to look at and a few lines of code to run.

## Contents

Chapter 1 is ready to read. The rest is on the way.

| Chapter | What's inside |
| --- | --- |
| [1. Basics of Quantum Computing](ch1/index.md) | [What is quantum computing?](ch1/what-is-quantum-computing.md), [qubits](ch1/qubit-and-superposition.md), [Dirac notation](ch1/dirac-notation.md), [measurement](ch1/measurement.md), [the Bloch sphere](ch1/bloch-sphere.md) |
| 2. Quantum Gates and Circuits | Single-qubit gates, interference, tensor products, controlled gates, building a simulator |
| 3. Entanglement | Bell states, quantum key distribution, teleportation, superdense coding, Bell inequalities |
| 4. First Quantum Algorithms | Oracles, Deutsch–Jozsa, Bernstein–Vazirani, Simon, Grover |
| 5. The Quantum Fourier Transform and Shor's Algorithm | Fourier transform, phase estimation, period finding, factoring |
| 6. Hardware and Errors | Hardware, density matrices, noise, error mitigation, error correction |
| 7. Variational Quantum Algorithms | Hamiltonians, parameterized circuits, VQE, QAOA |
| 8. Quantum Machine Learning | Data encoding, quantum kernels, quantum neural networks, the limits of training |

## Setup

Everything in Chapter 1 runs on Python and NumPy. From Chapter 2 on we'll also use Qiskit, so Python 3.11 or newer is a good choice. All the code runs on your own computer, and you won't need an account on a quantum machine.

```bash
pip install numpy
```

## References

- Michael A. Nielsen and Isaac L. Chuang, *Quantum Computation and Quantum Information*, Cambridge University Press
- Google Quantum AI and Collaborators, [Quantum error correction below the surface code threshold](https://arxiv.org/html/2408.13687v1), 2024
- Jens Eisert and John Preskill, [Mind the gaps: The fraught road to quantum advantage](https://arxiv.org/html/2510.19928v2), 2025
