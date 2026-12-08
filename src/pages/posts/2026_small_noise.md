---
layout: ../../layouts/Post.astro
title: "Small-Noise is All You Need: Fast and Precise Estimation of Compute-in-Memory Accuracy Loss"
authors: Soojung Bae, Tanner Andrulis, Vivienne Sze, Joel S. Emer
venue: ICCAD 2026
date: 2026-11-08
categories: [Publications, Compute-In-Memory]
links:
  Paper: /posts/2026_small_noise/paper.pdf
  Code: https://github.com/Accelergy-Project/accuracim
---

Analog Compute-in-Memory (CiM) can reduce the energy and latency of Deep Neural Network
(DNN) accelerators by leveraging memory arrays to reduce data movement and perform
low-power, high-throughput analog computations. However, analog and digital nonidealities
in CiM systems can cause DNN accuracy loss. While estimating this loss is essential to
explore the CiM design space, it is slow, requiring compute-intensive simulations on large
datasets (*e.g.*, >50,000 samples) for every hardware configuration.

In this work, we use small-signal linearity to quickly and precisely estimate accuracy
loss. This lets us perform full-dataset simulations for a small subset of hardware
configurations and predict accuracy for a broader design space. Specifically, we
demonstrate: **(1)** The Scaling Law lets us measure the error for a noise source once and
scale it to other noise magnitudes. **(2)** The Additivity Law lets us measure the error
for each noise source independently and sum the errors to estimate accuracy for
combinations of sources.

We integrate these into AccuraCiM, which quickly and precisely estimates accuracy to find
low-energy, high-accuracy CiM designs. In reasonable-loss regimes (<3% loss), AccuraCiM
achieves up to 188× speedup while modeling accuracy loss within <0.4% of exhaustive
simulation, which evaluates every hardware configuration on the full dataset. This enables
AccuraCiM to serve as a fast simulation framework for early-stage design decisions.
