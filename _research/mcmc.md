---
name: "mcmc-od"
title: "Bayesian Orbit Determination with MCMC and State Transition Tensors"
date: 2026-08-01 10:00:00 -0600
collection: research
tags: [orbit determination, small bodies, MCMC, nonlinear estimation, uncertainty quantification]
excerpt: "Ensemble MCMC accelerated by high-order flow expansions, sampling full non-Gaussian posteriors for small-body orbit determination."
header:
  teaser: assets/img/mcmc-bimodal.jpg
---

<img src="/assets/img/mcmc-bimodal.jpg" alt="Bimodal cross-track posterior of a Bennu particle: exact dynamics, STT-2, and a bank of STMs compared with a single STM and the batch solution" loading="lazy">

<p class="pillar-label">Contribution 3: Estimation Framework</p>

**Research question.** How can orbit determination use a tractable nonlinear framework that fully characterizes non-Gaussian posteriors, instead of relying on linearization and covariance alone?

Batch least squares and Kalman filters linearize the dynamics and keep only the first two moments. Near small bodies, observations are weak, arcs are short, and the dynamics are nonlinear. In that setting these methods can converge to **biased, statistically inconsistent** solutions whose post-fit residuals still look fine. **Markov Chain Monte Carlo** samples the posterior itself, but each likelihood evaluation normally requires a full propagation.

### MCMC–STT

- **Affine-Invariant Ensemble Sampler** (Goodman & Weare, via `emcee`) with only a few interpretable hyperparameters.
- **High-Order State Transition Tensors** replace repeated numerical integration with tensor contractions. The cost is paid once on the reference trajectory, and each later evaluation is independent of the force model's fidelity.
- **Practical Setup:** Initialization at the MAP estimate, sampling in whitened coordinates, and convergence checks based on integrated autocorrelation time.
- **General Likelihoods:** Heavy-tailed (Student-t), non-Gaussian, or even discontinuous measurement models.

### Results: Particle Tracking at (101955) Bennu

- **Optical-Only Arc:** Linearized OD converges with clean residuals, but the answer is biased along a one-dimensional null space. MCMC walkers move away from it to the correct posterior basin, which residuals alone would not reveal.
- **Doppler-Only Arc:** The least-squares solution is consistent, but the posterior is clearly **non-Gaussian** (skewed in position and velocity), which a covariance cannot capture.
- **Speed:** STM-based evaluations are about **1000× faster** than full propagation. A converged 5×10⁵-step run takes 3.6 h instead of an estimated ~100 days.

### Journal Extension

The journal version, in preparation for *Acta Astronautica*, extends the conference paper with:

- **Optical Multimodality:** A Bennu particle case in which the batch solution can stop in a shallow local minimum. The posterior has two lobes, and the STT and STM-bank likelihoods find the one that contains the truth.
- **Banks of First-Order STMs:** A surrogate likelihood built only from state transition matrices, which also finds both lobes.
- **Non-Gaussian and Hierarchical Priors:** Uniform priors on gravity coefficients, and a prior scale sampled together with the other parameters, which recovers the truth when the assumed prior covariance is too small.
- **Gaussian Mixture Propagation** of the posterior beyond the data arc.

### Next Steps: Hera Gravity Science

The framework will serve as a complementary check on Hera OD from the Detailed Characterization Phase onward, compared against the baseline estimator of the University of Bologna radio science team.

{% include related-pubs.html %}

[Code on GitHub](https://github.com/giovannifereoli/MCMC-STT-OD){: .btn .btn--primary } [All Publications](/publications/){: .btn .btn--inverse }
