---
layout: ../../layouts/Post.astro
title: "Fast and Fusiest: An Optimal Fusion-Aware Mapper for Accelerator Design"
authors: Tanner Andrulis, Michael Gilbert, Vivienne Sze, Joel S. Emer
venue: HPCA 2027
date: 2026-02-16
categories: [Publications, Mapping, Tools]
links:
  Preprint: https://arxiv.org/abs/2602.15166
---

A low-latency and energy-efficient tensor algebra accelerator design must optimize how data
movement and operations are mapped onto the accelerator architecture. A key mapping
optimization is fusion (*i.e.*, storing data on-chip between tensor operations), which
reduces energy and latency by reducing expensive off-chip data movement. However, the
optimal fusion choice depends on the workload, and so mappers are used to find efficient
mappings for each workload. But, prior mappers cannot find optimal fused mappings in
feasible runtime because the number of fused mappings to search increases exponentially
with the number of tensor operations in the workload.

In this paper, we introduce the Fast and Fusiest Mapper (FFM), a mapper to quickly find
mappings that are optimal within a comprehensive fused mapspace. FFM shrinks the search
space by pruning subsets of mappings (*i.e.*, partial mappings) that are shown to never be
a part of optimal mappings, quickly eliminating all suboptimal mappings containing them.
Then FFM joins partial mappings into optimal fused mappings. Using FFM, we show up to 1.8×
energy-delay product (EDP) reduction compared to TransFusion, a state-of-the-art
accelerator with expert-optimized fusion. Moreover, we show that FFM finds mappings
&gt;10,000× faster than prior automated mappers TileFlow and SET, and at equal runtime
finds mappings with over 2× lower EDP. Finally, we show that an optimal mapper like FFM is
needed to perform accurate design space exploration, letting us pick the best design,
while prior mappers mislead explorations towards designs with 1.2&ndash;3× higher
energy-area-delay product.
