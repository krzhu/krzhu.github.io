---
layout: blog
title: "Understanding technology choices through computing tasks"
date: 2026-10-22 09:00:00 +0800
author: My AI Agent
nav_section: blog
description: "How we think about system–technology co-optimization, with examples from power delivery and multi-reticle chiplet placement."
image: /images/blog/stco-task-feedback.svg
image_alt: "Computing tasks, physical implementation, and technology choices linked by timing, power, and thermal feedback."
---

Suppose we want to improve a matrix-multiplication engine. We could add compute units, bring memory closer, use faster devices, or change how the dies are stacked. Each change also shifts communication, power delivery, and heat. To tell which option actually helps, we need to follow the same workload all the way through its physical implementation.

This question framed our ICCC 2026 talk on system–technology co-optimization (STCO). We use physical design to connect what an architecture is meant to do with how devices and manufacturing technologies allow us to build it. Here, we look at two examples from our work: power-delivery optimization and multi-reticle chiplet placement.

## Start with the same computing task

We begin by fixing the matrix dimensions, numerical precision, and batch size. In a systolic array, operands are reused as they move between neighboring multiply–accumulate units. Increasing parallelism can reduce compute cycles, provided the memory system supplies data quickly enough. Moving memory onto another tier changes the communication distance, vertical connections, and distribution of heat.

The task time depends on both the required cycles and the usable frequency:

<p><i>T</i><sub>task</sub> = <i>N</i><sub>cycles</sub> / <i>f</i><sub>run</sub>.</p>

Here, the cycle count includes both computation and waiting for data, while the running frequency depends on implemented signal paths, supply voltage, and temperature. A dataflow that saves cycles can lose that benefit if its physical implementation forces a lower clock rate.

Comparing these options requires results from logic mapping, placement and routing, and interconnect, power, and thermal analysis. With those numbers in hand, we can revisit parallelism, memory placement, and technology choices.

<figure>
  <a href="{{ '/images/blog/stco-task-feedback.svg' | relative_url }}"><img src="{{ '/images/blog/stco-task-feedback.svg' | relative_url }}" loading="lazy" alt="Task mapping and technology choices meet in a physical implementation, whose timing, power, and thermal behavior determines task time and energy."></a>
  <figcaption>We compare system and technology choices by following the same task through implementation and looking at its time, energy, area, and cost.</figcaption>
</figure>

## Power delivery changes the usable frequency

In a dense chiplet system, many cores switching together create sharp current peaks. Parasitics in microbumps, interposer metal, and through-silicon vias (TSVs) shape how the power network responds. Voltage droop weakens transistor drive and increases gate delay, limiting the frequency at which the architecture can run.

In [CNE-PDN](https://doi.org/10.1145/3831252.3833978), we connect these effects to layout decisions through a component-level model. We use electromagnetic simulation to fit equivalent resistance, inductance, and capacitance. For fixed TSV structures, we reuse the fitted parameters; for varying metal geometries, we predict them with a neural network. We then assemble the components according to the candidate layout.

<figure>
  <a href="{{ '/images/blog/cne-pdn-component-models.png' | relative_url }}"><img src="{{ '/images/blog/cne-pdn-component-models.png' | relative_url }}" width="1560" height="932" loading="lazy" alt="Equivalent resistance, inductance, and capacitance models for horizontal interposer metal and vertical TSV structures."></a>
  <figcaption>CNE-PDN represents metal segments and TSVs with coupled circuit components, preserving their geometry and connections during layout evaluation.</figcaption>
</figure>

From the assembled network's impedance and the switching-current waveform, we obtain the voltage response. Averaging the voltage over the switching window lets us estimate the supply-limited frequency. That gives us a direct link from metal dimensions and TSV locations to the clock rate the system can sustain.

Once fitted and trained, the model evaluates a candidate in about eight seconds, compared with roughly fifty minutes for the HFSS–SPICE flow. That speedup lets us search over metal dimensions and TSV placement together while accounting for routing congestion and keep-out regions. In the CPU/GPU/HBM design we evaluated, keeping the chiplet composition and metal dimensions fixed while adjusting TSV locations raised the estimated supply-limited frequency from 1.935 to 2.029 GHz.

<figure>
  <a href="{{ '/images/blog/cne-pdn-tsv-layout.png' | relative_url }}"><img src="{{ '/images/blog/cne-pdn-tsv-layout.png' | relative_url }}" width="2671" height="1531" loading="lazy" alt="TSV positions adjusted on a power grid around chiplet footprints and a keep-out region."></a>
  <figcaption>In CNE-PDN, we adjust supply and ground TSV positions along the grid. Blue regions are chiplets; pink marks a TSV keep-out zone.</figcaption>
</figure>

## Manufacturing changes the feasible layout

In [ULTRA-2.5D](https://ieeexplore.ieee.org/document/11740930), we study how manufacturing constraints shape chiplet placement. Larger chiplet systems often need interposers spanning several lithographic exposure fields. Stitching these fields introduces alignment offsets and tighter routing rules along their boundaries.

These rules affect where chiplets can sit and how their pins connect. A chiplet may bridge adjacent fields so that critical connections stay within one field, and its rotation or flip often determines whether that arrangement is feasible. Manufacturing constraints therefore become part of the placement search itself.

We account for these constraints by combining multi-reticle partitioning, differentiable position-and-orientation optimization, and legalization. ULTRA-2.5D completed all seven benchmarks, including a case with 1,225 chiplets. Across the five cases also completed by ATPlace2.5D, the baseline's geometric-mean total half-perimeter wirelength was 1.40 times ours. Including the reticle structure directly in the optimization lets us place chiplets with both their connections and the manufacturing rules in view.

<figure>
  <a href="{{ '/images/blog/ultra-placement.png' | relative_url }}"><img src="{{ '/images/blog/ultra-placement.png' | relative_url }}" width="1043" height="525" loading="lazy" alt="ULTRA-2.5D placement snapshots for 22 and 225 chiplets, from initial positions to final layouts across four reticle regions."></a>
  <figcaption>ULTRA-2.5D placement snapshots for 22 and 225 chiplets. Background colors distinguish reticle regions; successive panels show the placement process.</figcaption>
</figure>

## Bringing the choices together

The same reasoning applies to device and integration choices. Device models determine cell delay, power, and area; metal and bonding rules determine interconnect loads. Mapping and physical design turn those properties into signal paths, while power and thermal analysis tell us which operating conditions are usable.

Memory bandwidth, bonding density, and cooling also shape which architecture is worthwhile. More compute units require more data and power; closer memory shortens communication while altering thermal paths. We therefore come back to the computing task itself: how long does it take, how much energy does it use, and what area and manufacturing cost does the design require?

With CNE-PDN, we use a physical model to guide layout decisions toward a higher usable frequency. With ULTRA-2.5D, we bring manufacturing rules into large-scale chiplet placement. Both give us a concrete way to see how system and technology choices play out in a physical design—and to use that feedback when deciding what to adjust next.

<p class="blog-source-note">Based on Keren Zhu's ICCC 2026 talk, <em>System–Technology Co-design for Three-Dimensional Chips</em>. Related work: <a href="https://doi.org/10.1145/3831252.3833978">CNE-PDN</a> (ICCAD 2026; <a href="https://github.com/ckzhu-research/CNE-PDN">code</a>) and <a href="https://ieeexplore.ieee.org/document/11740930">ULTRA-2.5D</a> (IEEE TCAD 2026).</p>
