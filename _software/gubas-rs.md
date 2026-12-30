---
name: "GUBAS-RS"
title: "GUBAS-RS"
date: 2026-05-16 12:00:00 -0000
collection: software
excerpt: "Rust port of the GUBAS binary-asteroid simulator with automatic-differentiation Jacobians and OD sensitivities."

header:
  teaser: assets/img/didymos.png
---

**GUBAS-RS** (**G**eneral **U**se **B**inary **A**steroid **S**imulator, Rust) is an open-source Rust port of the original C++ GUBAS integrator.

It models the **coupled translational and rotational dynamics** of binary asteroid systems with the Hou (2016) Full Two-Body Problem (F2BP) formulation, using inertia integrals $$T_{ijk}$$ and truncated mutual-gravity series expansions for potential, forces, and torques.

### Core Capabilities

- **Exact Jacobians via Forward-Mode Automatic Differentiation** (dual numbers), avoiding finite-difference approximations.
- **State Transition Matrix (STM) Propagation** together with the trajectory.
- **Augmented Parameter Sensitivities** with respect to inertia integrals of both bodies, with independent harmonic degree/order settings per body.
- **Stokes Coefficient Conversion**, mapping $$\partial x/\partial T_{ijk}$$ to spherical harmonic coefficient sensitivities $$\partial x/\partial C_{lm}$$ and $$\partial x/\partial S_{lm}$$ (Tricarico 2008).
- **Python Interface (PyO3/maturin)** so the solver can be called directly from orbit-determination workflows without subprocess overhead.
- **Fast Adaptive Propagation from Python:** `model.propagate(t_eval, stm=True)` runs DOP853 with dense output in Rust. Two hours of Didymos with its 30×30 STM at 121 epochs take 0.19 s.
- **[Scarabaeus](/software/scb) Bridge:** `gubas.scb` serves the binary's ephemeris (and an SPK) and its full gravity field as a Scarabaeus `CustomDynamicModel`.

### Practical Use

The repository includes binary and Python workflows, example scripts, and Didymos–Dimorphos-style inputs for simulation and OD-oriented sensitivity studies.

### Project Link

[Visit GUBAS-RS on GitHub](https://github.com/giovannifereoli/GUBAS-RS){: .btn .btn--primary .btn--large}

If you are interested in installation, examples, tests, and implementation details, please check the repository documentation.
