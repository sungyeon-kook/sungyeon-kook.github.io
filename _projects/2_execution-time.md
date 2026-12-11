---
layout: page
title: Execution Time under Real Decoders
description: A runtime model that charges every T layer for the time the decoder needs to catch up.
img: assets/img/projects/cr_runtime.png
importance: 2
category: fault tolerance
related_publications: true
---

A teleported T gate cannot be corrected until the syndrome data before it have been decoded. I built an execution-time model that charges every T layer for this wait, so that decoder speed and backlog enter the runtime of a fault-tolerant circuit directly.

Applied to quantum Crandall reduction, a modular-reduction circuit with lower T count and depth, the model showed that the new circuit needs about a third of an optimized baseline's runtime under realistic decoder speeds, and that the gain grows exponentially once a decoder backlog forms. At n = 20 under a Sparse Blossom decoder, the estimated runtimes are 0.60 s and 0.73 s for the two Crandall variants, against 1.90 s for optimized folding Barrett reduction.

<div class="row justify-content-sm-center">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/cr_runtime.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Estimated execution time of modular-reduction circuits under (a) a neural-network decoder, where the backlog grows with T-depth, and (b) a Sparse Blossom decoder.
</div>

**Paper:** C. Lee\*, S. Kook\*, W. Song, K. Bae, W. Lee, I. Sohn, "Efficient Quantum Modular Reduction: Crandall Reduction and Its Fault-Tolerant Resource Analysis," under review at _Scientific Reports_ (\*co-first authors). [arXiv:2608.11563](https://arxiv.org/abs/2608.11563)
