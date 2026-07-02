
A repository for quantum FHE research notes and toy simulations.

## Overview

This repository is intended to compile quantum-related resources, code, and documentation. 

## Structure

- Clifford-scheme.ipynb: based on [Anne Broadbent, Stacey Jeffery: Quantum homomorphic encryption for circuits of low T-gate complexity](https://arxiv.org/abs/1412.8766). Exploring the idea of using quantum one-time-pad and classical homomorphic encryption suite for quantum homomorphic encryption. 
- Encrypted-cnot.ipynb: based on [Urmila Mahadev: Classical Homomorphic Encryption for
Quantum Circuits](https://arxiv.org/abs/1708.02130). The correction of non-pauli error by a Toffoli gate using encrypted CNOT operation implemented by a trapdoor claw-free function pair. 
- Remote-state-preparation-dss.ipynb: based on [Yfke Dulek, Christian Schaffner, Florian Speelman): Quantum
homomorphic encryption for polynomial-sized circuits](https://arxiv.org/abs/1603.09717) and [Aparna Gupte, Vinod Vaikuntanathan: How to Construct
Quantum FHE, Generically](https://arxiv.org/abs/2406.03379). Correcting non-pauli error by a T gate using DSS gadget, emphasis on the remote state preparation and data teleportation in the permutation branching algorithm. 


## Dependencies 
- Python
- Jupiter Notebook
  
### Python libraries
- qiskit
- qiskit_aer
- tenseal
- numpy
  
