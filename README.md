# Quantum Coin Flip – Random Bit Generator

## Project Overview
The Quantum Coin Flip is a quantum computing project that generates random binary outcomes (0 and 1) using quantum superposition and measurement.

The project is implemented using Python and Qiskit in Google Colab.

## Problem Statement
Traditional computer programs generate random numbers using mathematical algorithms. This project demonstrates how quantum computing can generate random binary outcomes using the principles of quantum mechanics.

## Objectives
- Understand basic quantum computing concepts.
- Create a quantum circuit using Qiskit.
- Apply the Hadamard gate to create superposition.
- Measure the qubit to generate random bits.
- Analyze the probability distribution of measurement results.

## Technologies Used
- Python
- Google Colab
- Qiskit
- Qiskit Aer
- Matplotlib

## Concepts Used
- Qubit
- Quantum Superposition
- Hadamard Gate
- Quantum Measurement
- Random Bit Generation

## Implementation
1. Installed Qiskit, Qiskit Aer and Matplotlib.
2. Created a quantum circuit with one qubit and one classical bit.
3. Applied the Hadamard gate to the qubit.
4. Measured the qubit.
5. Executed the circuit using the Aer simulator.
6. Generated random binary sequences.
7. Analyzed the measurement results.
8. Visualized the results using graphs.

## Experimental Results

| Number of Shots | Number of 0s | Number of 1s |
|---|---:|---:|
| 100 | 56 | 44 |
| 1,000 | 488 | 512 |
| 10,000 | 5,027 | 4,973 |

### Probability Analysis
- 100 shots: 56% zeros and 44% ones.
- 1,000 shots: 48.8% zeros and 51.2% ones.
- 10,000 shots: 50.27% zeros and 49.73% ones.

The results show that the observed probabilities approach the expected 50:50 distribution as the number of measurements increases.

## Random Bit Sequence

One generated 20-bit sequence:

`11100110010010001101`

## Conclusion
The project demonstrates how quantum superposition and measurement can be used to generate random binary outcomes. The Qiskit Aer simulator helped execute quantum circuits and analyze measurement results.

## Future Scope
- Generate longer random bit sequences.
- Explore multi-qubit quantum circuits.
- Test the implementation on real quantum hardware.
- Study quantum random number generation in greater detail.

## How to Run
1. Open the project notebook in Google Colab.
2. Install the required libraries:
   `pip install qiskit qiskit-aer matplotlib pylatexenc`
3. Run the notebook cells in order.
4. Observe the quantum circuit, measurement results and graphs.

## Author
Individual Quantum Computing Internship Project.
