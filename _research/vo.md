---
name: "vo-od"
title: "Map-Free Optical Orbit Determination from Epipolar Constraints"
date: 2026-06-01 10:00:00 -0600
collection: research
tags: [orbit determination, optical navigation, epipolar geometry, small bodies]
excerpt: "The epipolar constraint between consecutive images, processed directly as an orbit determination measurement with no shape model or landmark catalog. Validated on Dawn imagery of Vesta."
header:
  teaser: assets/img/vesta-epipolar.jpg
---

<img src="/assets/img/vesta-epipolar.jpg" alt="Feature displacements between Dawn Framing Camera images 32 and 33 of Vesta, taken 301 s apart in the RC3 phase" loading="lazy">

<p class="pillar-label">Contribution 2: Measurement Model</p>

**Research question.** Can optical orbit determination near a small body work on the first approach, before a shape model or landmark catalog exists, and determine the body's pole together with the spacecraft state?

Optical orbit determination (OD) near a small body relies on the line of sight to the center of the body and on the lines of sight to cataloged surface landmarks. Building that catalog takes time, and it does not exist on the first approach. Loosely coupled visual odometry avoids the catalog but feeds the filter preprocessed relative poses, whose errors are correlated in time and biased (**filter cascades**), and it usually treats the pole as known.

### Approach

- **Epipolar Residuals in the Filter:** Each feature correspondence between consecutive images contributes one scalar residual, $$y=-\mathbf{z}_k^\top\mathbf{E}_{k,k+1}\mathbf{z}_{k+1}$$. No relative pose, direction of motion, or landmark position is estimated.
- **Analytic Partials:** Derivatives with respect to the spacecraft positions at both image times, the pole right ascension and declination, the spin angle, and per-image camera pointing corrections are mapped to the epoch state with the STM and processed by an iterated square-root information filter.
- **Measured Noise:** Matches are refined by least-squares matching on the image intensities, which lowers their noise from 0.10 to 0.021 px. The noise is estimated from the images before the OD and mapped over the detector, keypoints shared by consecutive pairs enter one pair only, and residuals are averaged in image-plane buckets.
- **What the Data Determine:** The baseline of an image pair is dominated by the rotation of the body, so the data determine the pole and the azimuth of the spacecraft about it. On a near-polar orbit this is the cross-track position. The measurement is scale-invariant, so radial and along-track need other data.

### Results: NASA Dawn at (4) Vesta, RC3 Phase

- 65 real Framing Camera images. Post-fit residuals match the noise measured before the OD.
- The cross-track position error drops from **2.4 to 0.2 km**.
- The pole is determined to 4.5 and 7 mdeg (right ascension, declination; formal 1.5 and 0.34 mdeg) and lies within 6.4 and 2.3 mdeg of the final Dawn solution, **closer than the landmark-based solution** of the navigation team after RC3.
- In a Monte Carlo trade study on real and synthetic correspondences, the mean NEES is 2.52 and 2.80 against an expected 3. Without the pointing corrections the solution is inconsistent.
- Adding center-finding brings the along-track error from 36 to 1.0 km. In a covariance analysis, a single 1 km range reduces the radial standard deviation from 29 to about 1 km.

### Next Steps: Hera at Didymos

Epipolar and CloudNav-style measurements will be combined with Doppler and ranging for Hera gravity science and compared with SPC-based solutions from the University of Bologna radio science team.

{% include related-pubs.html %}

[All Publications](/publications/){: .btn .btn--inverse }
