# Dynamic Debonding in Sandwich Structures — Reduced-Order Model

## Research Overview

This research investigates dynamic face/core debond propagation in sandwich single cantilever beams (SCBs) through a physics-based reduced-order computational model developed in MATLAB.

The model combines Timoshenko beam theory with an elastic foundation formulation to predict debond initiation, propagation and arrest without resolving the full two- or three-dimensional continuum problem.

## Research Objectives

- Develop a reduced-order computational framework for dynamic debonding.
- Establish physically motivated initial conditions accounting for crack-tip blunting.
- Predict debond propagation speed, distance and arrest.
- Investigate the influence of initial debond length and driving energy.
- Assess numerical stability, convergence and energy conservation.

## Computational Methodology

1. Timoshenko beam theory and elastic foundation formulation.
2. Bisection-based crack initialization through constrained strain energy minimization.
3. Explicit finite difference-based time integration.
4. Energy-based spring failure criterion for debond advancement.
5. Numerical stability, mesh convergence and energy balance assessment.
6. Parametric investigation of fracture dynamics.

## Repository Structure

| Directory | Description |
|---|---|
| [01_Documentation](01_Documentation/) | Research presentation |
| [02_MATLAB_Solver](02_MATLAB_Solver/) | Reference solver and developmental implementations |
| [03_Results](03_Results/) | Reserved for verified numerical results |
| [04_Animations](04_Animations/) | Dynamic debonding animations |

## Research Presentation

[Download the research presentation](01_Documentation/presentation.pptx)

## MATLAB Implementation

- [Reference solver](02_MATLAB_Solver/reference_solver.mlx)
- [Animation solver — developmental version](02_MATLAB_Solver/animation_solver_development.mlx)
- [Driving energy study — developmental version](02_MATLAB_Solver/driving_energy_study_development.mlx)

The computational files are provided as MATLAB Live Scripts. Exact reproduction of the manuscript results using the archived scripts has not yet been independently verified.

## Dynamic Debonding Animations

| Initial driving energy | Animation |
|---|---|
| Gq/R = 2 | [View animation](04_Animations/debond_animation_GqR_2.mp4) |
| Gq/R = 4 | [View animation](04_Animations/debond_animation_GqR_4.mp4) |

These animations were generated during model development.

## My Research Contributions

- Assisted in developing the physics-based reduced-order MATLAB fracture solver.
- Implemented and refined bisection-based crack initialization and explicit finite difference-based crack advancement.
- Conducted parametric investigations of initial debond length and driving energy.
- Contributed to numerical verification, visualization and interpretation of fracture dynamics.

## Research Team

- Minh Hung Nguyen
- Abid Abyaz
- George A. Kardomateas

Georgia Institute of Technology

## Research Status

This repository documents an ongoing collaborative research project. The unpublished manuscript is not included.

## Citation

Please refer to [CITATION.cff](CITATION.cff) for citation information.

## Keywords

Dynamic fracture mechanics · Sandwich structures · Interfacial debonding · Reduced-order modelling · Elastic foundation theory · Timoshenko beam theory · Finite difference method
