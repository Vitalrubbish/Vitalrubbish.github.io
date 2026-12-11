---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

{% include base_path %}

## [Lattice](https://github.com/Vitalrubbish/Lattice) *(Team Project, 2026)*
**Stack:** Rust, CUDA, eBPF  
An OS-level KV-cache manager (KCMM) and LLM inference engine developed as an Operating Systems course project. Implemented CUDA VMM paged memory (`cuMemCreate` / `cuMemMap`), GPU–CPU–NVMe 3-tier eviction (`TieringEngine`) with batched gather/scatter CUDA kernels, eBPF I/O latency tracing for `mmap`/`O_DIRECT` model loaders, and a C FFI (`libkcmm.so`).

---

## [GeoTX](https://github.com/Vitalrubbish/GeoTX) *(Solo Project, 2026)*
**Stack:** Python, PyTorch, CLIP  
A transfer-learning pipeline adapting [GeoCLIP](https://arxiv.org/abs/2309.16020v2) to street-view geo-localization datasets. Combines image-conditioned multi-scale spatial frequency fusion (`SigmaSelector`), LoRA fine-tuning on CLIP ViT-L/14, and geography-aware negative sampling.

---

## [RCompiler](https://github.com/Vitalrubbish/RCompiler) *(Solo Project, 2025)*
**Stack:** C++, LLVM IR  
A C++ compiler for `R`, a subset of Rust, developed for the SJTU ACM Class Compiler Design course. Supports lexical and syntactic analysis, semantic checking, and IR generation.

---

## [RISC-V CPU](https://github.com/Vitalrubbish/RISC-V-CPU) *(Solo Project, 2025)*
**Stack:** Python, Assassyn HDL  
An out-of-order RISC-V processor implemented in Assassyn with Tomasulo scheduling, featuring branch prediction and RISC-V M-extension support.

---

## [Gradient-Descent-Analysis](https://github.com/Vitalrubbish/Gradient-Descent-Analysis) *(Team Project, 2024)*
**Stack:** Python, NumPy, SymPy, Matplotlib  
CS1950 course project implementing and comparing Batch Gradient Descent (BGD), Stochastic Gradient Descent (SGD), and analytical least squares for linear regression and function extremum optimization, with convergence and trajectory visualization.
