# Split Common Fixed-Point Solver

## Overview

This project investigates computational methods for solving split common fixed-point problems, motivated by my research in fixed point theory and iterative algorithms in Banach spaces.

## Mathematical Problem

Let X and Y be Banach spaces, A: X -> Y a bounded linear operator, and T and S nonlinear mappings. The split common fixed-point problem seeks x* satisfying:

T(x*) = x*

S(Ax*) = Ax*

## Research Objectives

1. Implement classical split feasibility algorithms.
2. Investigate numerical convergence behaviour.
3. Develop inertial iterative methods.
4. Extend computations to finite-dimensional Banach spaces.
5. Explore applications in optimisation and machine learning.

## Technologies

- Python
- NumPy

## How to run the Project

Install dependencies:

python -m pip install -r requirements.txt

Run the solver:

python scfpp_solver.py

Generate a convergence plot:

python plot_convergence.py

## Author

Joel I. Akpakwa

M.Sc Mathematics, Akwa Ibom State University

## Project Status

Just initial numerical implementation. Further research algorithms and numerical experiments are under development.
