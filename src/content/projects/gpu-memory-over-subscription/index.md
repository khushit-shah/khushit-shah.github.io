---
title: "Observability-Aided GPU Memory Oversubscription"
description: "ISCA 2026 research into GPU memory access and eviction under oversubscription."
date: "2026-06-01"
---

**Pratheek B., Khushit S. Shah, and Arkaprava Basu · ISCA 2026**

Unified Virtual Memory lets GPU workloads exceed device memory, but eviction and migration choices become important as workloads put more pressure on memory. ObservUVM makes memory access observable so those policies can use information about what a workload is actually doing.

My work at IISc included NVIDIA GPU driver instrumentation and support for configurable eviction policies.

- [Published paper](https://doi.org/10.1109/ISCA66397.2026.00108)
- [SuperUVM research artifact and reproduction instructions](https://zenodo.org/records/19428841)
