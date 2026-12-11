---
layout: page
title: Direct-Coupled Magic-State Factories
description: CCZ magic-state factories 24% and 29% smaller than a re-optimized Litinski factory.
importance: 1
category: fault tolerance
related_publications: true
---

In a conventional surface-code CCZ factory, about a third of the area performs no distillation: it only moves T states between levels and corrects them.

I showed that this correction does not need its own patch. Reading a T state in the X or Y basis, chosen by the outcome of the preceding merge, performs the correction, so a state can be consumed where it is produced. I proved this rule for both rotation signs and checked it on every measurement branch.

Built on this rule, two direct-coupled factory architectures are **24% and 29% smaller** than Litinski's factory re-optimized under the same assumptions, without a larger space-time volume.

**Paper:** S. Kook, Y. Kang, I. Sohn, J. Heo, "Direct-Coupled Architectures for Magic-State Factories," under review at _IEEE Transactions on Quantum Engineering_. [arXiv:2606.24170](https://arxiv.org/abs/2606.24170)
