# Continuous Variable Quantum Steering in a Parametric Converter
**Author:** Samia Hamid | BS Physics, Fatima Jinnah Women University

## Project Overview
This repository contains the Wolfram Mathematica computational framework used to model continuous-variable (CV) quantum steering in a parametric converter. The code analytically derives complex covariance matrices to evaluate the boundaries of non-classical correlations.

## Key Findings & Simulations
The repository includes five primary simulations demonstrating the robustness and behavior of quantum steering under different physical conditions:

### 1. Effect of Thermal Noise
![Thermal Variation](Thermal_plot.jpg)
*   **Description:** Investigates the degradation of the steering parameter over time by varying the thermal photon count (\(n_{th}\)) while keeping the squeezed state fixed. 
*   **Result:** Demonstrates a clear threshold where increased thermal noise rapidly suppresses non-classical correlations.

### 2. Effect of Squeezing Parameters
![Squeezing Variation](Squeezing_plot.jpg)
*   **Description:** Investigates the enhancement of quantum steering by varying the difference in squeezing parameters (\(\Delta r\)) between the two modes.
*   **Result:** Demonstrates that a larger difference in squeezing parameters significantly increases the maximum achievable steering parameter.

### 3. Effect of Relative Phase
![Phase Variation](Phase_plot.jpg)
*   **Description:** Investigates how the relative phase (\(\phi\)) between the two squeezed states affects the steering parameter.
*   **Result:** Shows that steering is maximized at phase zero and degrades significantly as the phase shifts, establishing the critical importance of phase matching.

### 4. Effect of Cavity Damping
![Damping Variation](Damping_plot.jpg)
*   **Description:** Investigates the impact of the cavity damping rate (\(\kappa\)) on the survival of quantum steering over time.
*   **Result:** Demonstrates that higher damping rates cause rapid decoherence, severely limiting the time window in which quantum steering can be utilized for quantum information tasks.

### 5. Effect of Coherent Amplitude Variation
![Coherent Amplitude Variation](Coherent_plot.jpg)
*   **Description:** Investigates the impact of varying the coherent amplitude (\(\alpha\)) on the quantum steering parameter.
*   **Result:** Demonstrates that higher coherent amplitudes lead to a noticeable reduction in the maximum achievable steering, highlighting the sensitivity of non-classical correlations to coherent displacement.

## Methodology
The code uses standard Gaussian quantum optics formalism to construct the covariance matrices. The Mathematica scripts define the symbolic parameters, build the matrices, and evaluate the determinants to visualize the steering parameter over time.
