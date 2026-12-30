---
name: "ch"
title: "Interior Gravity Characterization of Small Celestial Bodies Using Cylindrical Harmonics"
date: 2026-03-01 10:00:00 -0700
collection: research
tags: [gravity, small bodies, cylindrical harmonics, orbit determination]
excerpt: "A practical cylindrical-harmonic gravity model for small celestial bodies, with a focus on interior estimation, local mass-change recovery, and near-surface accuracy."
header:
  teaser: assets/img/ch-eros.jpg
---

$$
\mathcal{U}_{\alpha}(\rho,\varphi,z)=\sum_{m=0}^{M}\sum_{n=1}^{N}
\mathcal{J}_m\!\left(\tfrac{j_{mn}\rho}{\alpha R^*}\right)
e^{-j_{mn}z/(\alpha R^*)}
\left[\mathscr{A}_{mn}\cos m\varphi+\mathscr{B}_{mn}\sin m\varphi\right]
$$

It is valid in any mass-free cylinder, whether inside, across, or beyond the Brillouin sphere. A virtual asymptotic boundary at $$\rho=\alpha R^*$$ keeps the basis discrete without forcing the potential to vanish on the cylinder wall.

### Key Results on (433) Eros

- **Accuracy:** A 25×25 field has mean relative potential error of 4.2×10⁻⁴ % and maximum below 0.005 %. Existing near-surface models can have errors of order 1–10 %.
- **Dynamics:** Over a 15-hour soft-landing trajectory, position error stays under 2 cm and velocity error under 0.02 mm/s against the polyhedral truth.
- **Uncertainty:** NEES tests against a 10,000-sample Monte Carlo confirm that linear covariance propagation with the fitted Jacobians is consistent.

### Ongoing Work

- **Interior Density Inference (Global Scale):** Near-surface cylindrical harmonic coefficients are inverted by least squares for the masses and locations of buried anomalies relative to a constant-density baseline, demonstrated on Eros. Spherical harmonics alone, cylindrical harmonics alone, and the two combined are compared on the same data.
- **Local Mass-Change Recovery:** An analytical mapping from coefficient changes before and after an event to surface density $$\Delta\sigma(\rho,\varphi)$$ and total mass change $$\Delta M$$, demonstrated on the OSIRIS-REx Touch-and-Go maneuver at Bennu and applicable to plume–surface interaction or regolith motion.
- **Hera:** Implementation in MONTE to use near-surface Juventas and GRASS gravimeter data at Dimorphos.

{% include related-pubs.html %}

[Code on GitHub](https://github.com/giovannifereoli/Interior-Gravity-Field-CH){: .btn .btn--primary } [All Publications](/publications/){: .btn .btn--inverse }
