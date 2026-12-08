---
layout: ../../layouts/Post.astro
title: "AccelForge: Comprehensive Modeling and Co-Design Framework for AI Accelerators"
authors: Tanner Andrulis, Michael Gilbert, Vivienne Sze, Joel S. Emer
venue: arXiv preprint
date: 2026-09-10
categories: [Publications, Tools, Mapping]
links:
  Paper: https://arxiv.org/abs/2609.11906
  Code: https://github.com/Accelergy-Project/accelforge
  Documentation: https://accelergy-project.github.io/accelforge/
---

Tensor algebra workloads, of which deep neural networks are prominent examples, are
energy-intensive workloads in modern datacenter and edge deployments, making accelerators
necessary to achieve energy efficiency and high throughput. To quickly evaluate and
iterate on accelerator designs, we need an accelerator modeling framework that captures
salient attributes of devices, circuits, architectures, workloads, as well as optimizing
the mapping of the workload onto the hardware.

In this paper, we introduce AccelForge, which improves upon existing accelerator modeling
frameworks in capabilities, speed, and ease-of-use. AccelForge unifies multiple works into
one framework, and it includes **(1)** composable user-defined and user-modifiable models
of devices, circuits, and architectures, **(2)** fast mappers that enable accurate
evaluation in orders of magnitude less (computer and human) time, and **(3)** easy-to-use
and easy-to-extend, yet still high performance, Python implementations of both the model
and mapper to enable rapid research and extension to novel optimizations.
