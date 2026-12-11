---
layout: page
title: Direct-Coupled Magic-State Factories
description: CCZ magic-state factories 24% and 29% smaller than a re-optimized Litinski factory.
img: assets/img/projects/ccz_layouts.png
importance: 1
category: fault tolerance
related_publications: true
---

<div class="row justify-content-sm-center">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ccz_layouts.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Layouts of Litinski&#39;s factory (L) and the two direct-coupled factories (D1, D2) selected under a 120-cycle output-period limit, drawn to scale. Yellow components are the interface that passes level-1 T states to level 2; D1 removes it entirely.
</div>

In a conventional surface-code CCZ factory, about a third of the area performs no distillation: it only moves T states between levels and corrects them.

Applying the adaptive-measurement principle of gate teleportation to the factory, I showed that this correction does not need its own patch. Reading a T state in the X or Y basis, chosen by the outcome of the preceding merge, performs the correction, so a state can be consumed where it is produced. I proved this rule for both rotation signs and checked it on all 4<sup>8</sup> measurement branches of the eight-rotation CCZ circuit.

<div class="row">
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ccz_adaptive.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
  <div class="col-sm-6 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ccz_circuit.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Left: adaptive X/Y consumption. The readout basis of the T-state patch is chosen from the merge outcome, so no correction patch is needed. Right: the eight-rotation CCZ distillation circuit, executed in four stages.
</div>

Built on this rule, two direct-coupled factory architectures are **24% and 29% smaller** than Litinski's factory re-optimized under the same assumptions, without a larger space-time volume. Without a period limit, the smallest D1 factory is 37% smaller than the smallest Litinski design.

<div class="row justify-content-sm-center">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/ccz_qubits_period.png" class="img-fluid rounded z-depth-1 w-75 mx-auto d-block" zoomable=true %}
  </div>
</div>
<div class="caption">
  Shortest output period each factory reaches with a given number of physical qubits.
</div>

**Paper:** S. Kook, Y. Kang, I. Sohn, J. Heo, "Direct-Coupled Architectures for Magic-State Factories," under review at _IEEE Transactions on Quantum Engineering_. [arXiv:2606.24170](https://arxiv.org/abs/2606.24170)
