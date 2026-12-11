---
layout: page
title: Moving Logical Information between Codes
description: Fault-tolerant switching from a Bacon-Shor code to a surface code, and logical measurements on higher-dimensional qLDPC codes.
img: assets/img/projects/rep_roundtrip.png
importance: 3
category: fault tolerance
related_publications: true
---

**Bacon-Shor to surface code.** In a quantum network, an asymmetric Bacon-Shor code carries a logical qubit across lossy links to a client that computes on a surface code. I proposed adapting magic-state injection to grow the small code into the large patch, keeping the Bacon-Shor gauges until the new stabilizers have a syndrome history, and simulated the protocol in Stim. Co-measuring same-type gauges and new stabilizers during the activation window keeps the stitching-window distance at m, where an abrupt switch would give distance 1.

<div class="row justify-content-sm-center">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/rep_roundtrip.png" class="img-fluid rounded z-depth-1" zoomable=true %}
  </div>
</div>
<div class="caption">
  Round trip between a central node and a client: the logical qubit travels in an asymmetric Bacon-Shor code, is switched into a surface code for computation at the client, and returns in a Bacon-Shor code for decoding at the center.
</div>

**Logical measurements on qLDPC codes.** For higher-dimensional hypergraph-product codes, I studied whether an auxiliary system shaped by a product logical operator can measure it without polylogarithmic overhead or a loss of distance, and found a construction whose distance is certified by one classical check per factor code.

**Paper:** W. Song, S. Kook, W. Lee, I. Sohn, "Asymmetry-Aided Measurement-Based Quantum Repeaters and Distributed Quantum Computing with a Decoder-Free Client," under review at _npj Quantum Information_; presented at AQIS 2026. [arXiv:2607.11238](https://arxiv.org/abs/2607.11238)
