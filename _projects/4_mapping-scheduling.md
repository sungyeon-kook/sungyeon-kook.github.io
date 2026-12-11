---
layout: page
title: Architecture-Aware Mapping and Scheduling
description: Fitting surface codes and their circuits onto hardware with limited connectivity and crosstalk.
importance: 4
category: fault tolerance
related_publications: true
---

**Routing qubits.** My first paper added routing qubits to fit a surface code onto a chip whose connectivity is too limited for the standard layout.

**Crosstalk-aware scheduling.** I formulated CNOT incompatibilities caused by superconducting crosstalk as a graph-coloring problem, identifying groups of stabilizer-measurement operations that can run in parallel, and scheduled the stabilizer CNOT network of a surface-code circuit at depth 8 under the imposed crosstalk constraints.

**Mapping and scheduling.** I also compared surface-code mapping methods on heavy-hexagon hardware and developed greedy DAG-based scheduling for quantum circuit transpilation and for lattice-surgery checkerboard architectures.

**Paper:** S. Kook, Y. Kang, J. Heo, "Limited Connectivity Quantum Architectures: Enhancing Surface Code Implementation Through Routing Qubits," ICTC 2024 (oral). [IEEE Xplore](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10826661)
