---
layout: page
title: Driving-Style-Adaptive (DSA) Motion Forecasting
description: Reproduction and environment-adaptive extension of the NeurIPS 2025 DSA trajectory prediction framework.
importance: 1
category: research
related_publications: false
---

### Overview

This research project reproduces and extends the NeurIPS 2025 **Driving-Style-Adaptive (DSA)** trajectory prediction framework for autonomous driving on the **Argoverse 1** and **HighD** datasets.

### Key Work

- **Baseline Reproduction & Benchmarking**: Trained and evaluated the DSA framework on NVIDIA RTX A5000 GPUs via Slurm, achieving refined ADE / FDE metrics of **1.391 m / 3.028 m** on Argoverse 1.
- **Environment-Adaptive Extension**: Investigating how road geometry, weather/surface conditions, and traffic density alter driving styles, and designing an **Environment-Aware Gating** mechanism combining Bernstein, Chebyshev, and Legendre polynomial bases.
- **Multi-Agent & Vehicle-Class Modeling**: Exploring extensions for neighboring vehicle driving-style interactions, long-term trajectory style classification, and commercial vehicle categories (trucks/buses).

### Tech Stack

`PyTorch` · `CUDA` · `Argoverse API` · `HighD` · `Slurm` · `NVIDIA RTX A5000`
