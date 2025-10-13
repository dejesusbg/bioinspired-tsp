# Traveling Salesperson Problem

This repository provides implementations of multiple algorithms to solve the Traveling Salesperson Problem (TSP), a classic optimization problem aimed at finding the shortest possible route visiting a set of cities and returning to the starting point.

## Implemented Algorithms

The repository includes the following algorithms:
- **Simulated Annealing**: A probabilistic optimization technique inspired by the annealing process in metallurgy.
- **Ant Colony Optimization**: A swarm intelligence algorithm mimicking the foraging behavior of ants.
- **Christofides Algorithm**: A heuristic algorithm for solving TSP in metric spaces, guaranteeing a solution within 1.5 times the optimal.

## Dataset

The `data/wg59.txt` file contains coordinates for 59 cities, representing a well-known TSP benchmark problem (Western Germany 59).

## Usage

To compare the performance of the implemented algorithms, run the `main.py` script:

```bash
python main.py
```

This script executes a comprehensive analysis, including parameter tuning, convergence behavior, and performance metrics. The output includes visualizations (plots) and statistical summaries for each algorithm.

## Requirements

The following Python libraries are required:
- `numpy`: For numerical computations.
- `matplotlib`: For generating plots.

Install the dependencies using pip:

```bash
pip install numpy matplotlib
```

## Notes

- The analysis results are displayed as plots and saved in the project directory for further inspection.
