# Collapse-of-ecosystems
## Mathematical modelling of ecological stability, species interactions and extinction cascades using systems of ODE's

## Overview

How resilient is an ecosystem to the disappearance of one of its species?

Ecological communities consist of multiple interacting populations. Changes in one population can propagate through the interaction network, potentially destabilizing the entire ecosystem.

This project investigates the mathematical mechanisms underlying ecological stability, resilience and extinction cascades.

The main objective is to understand how the structure and strength of species interactions influence the ability of an ecosystem to withstand perturbations.

## Research Questions

- Under what conditions can an ecological community maintain the coexistence of all its species?
- How does the interaction network influence local stability?
- Can the removal of a single species trigger secondary extinctions?
- Which species have the greatest impact on ecosystem resilience?
- How accurately can local stability indicators predict the response to large perturbations?

## Mathematical Framework

The project begins with generalized Lotka-Volterra / Darwin interaction systems:

```math
\frac{dx_i}{dt}
=
x_i \left( r_i + \sum_{j=1}^{n} a_{ij}x_j \right)
```

where:

- $x_i$ represents the population of species $i$.
- $r_i$ is its intrinsic growth rate.
- $a_{ij}$ describes the effect of species $j$ on species $i$.

The interaction matrix is defined as:

$$
A=(a_{ij})_{i,j=1}^{n}
$$

The mathematical analysis will focus on:

- Equilibrium points and their local asymptotic stability
- Jacobian matrices and eigenvalue analysis
- Nonlinear dynamical behaviour
- Perturbation theory and resilience
- Species removal and extinction cascades

## Computational Approach

Numerical experiments will be developed in Python using:

- NumPy and SciPy
- Matplotlib
- NetworkX
- Jupyter Notebooks

The simulations will investigate the effects of changing interaction structures, perturbing population abundances and removing individual species.

## Project Structure

- `docs/`: Mathematical theory and model formulation.
- `src/`: Numerical implementation.
- `experiments/`: Computational experiments.
- `data/`: Ecological interaction datasets.
- `figures/`: Visualizations and results.

## Status

Work in progress. Currently developing the mathematical framework and defining the numerical experiments.

## References

Scientific literature and data sources will be documented throughout the project.
