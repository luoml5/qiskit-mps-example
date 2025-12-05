# QAOA MaxCut Solver with Qiskit Tensor Network

A implementation of the Quantum Approximate Optimization Algorithm (QAOA) using Qiskit's Tensor Network simulator (Matrix Product State). This project demonstrates solving the MaxCut problem on large-scale graphs (up to 60 qubits) with pre-compiled circuits and LQA parameter initialization.

## Project Info
- **Author**: luoml
- **Version**: 0.0.1
- **Date**: 2025-12-05

## Features
- **Large Scale**: Simulates up to 60 qubits using `AerSimulator(method='matrix_product_state')`.
- **Performance**: Utilizes Linear QAOA (LQA) parameter scheduling for better convergence at deeper layers ($p=6$).
- **Efficiency**: Separates circuit compilation and execution to save runtime.

## Requirements

The code has been tested with the following package versions:

- `python` >= 3.10.19
- `qiskit` == 1.3.2
- `qiskit-aer` == 0.16.0
- `networkx` == 3.4.2

## Installation

```bash
pip install qiskit==1.3.2 networkx==3.4.2 qiskit-aer==0.16.0 numpy