---
type: CommandRun
title: Query Hugging Face for llama-cpp Python wheels
description: SSH to pve.local, list cp311 manylinux x86_64 wheels
resource: agentmemory://observation/obs_mtg4t10z_a7473db464a4
tags: ["Hugging Face API", "Python wheel", "llama.cpp", "manylinux", "SSH", "commandrun"]
timestamp: 2026-08-30T18:17:09.487086+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.local queried the Hugging Face datasets API for AIencoder/llama-cpp-wheels, filtered the siblings for Python 3.11 manylinux x86_64 wheels, sorted them, and printed the last 10. The result shows llama_cpp_python 0.3.9 wheels with various hardware acceleration backends, useful for selecting the correct wheel for installation.

## Facts
- Executed SSH command on pve.local to query https://huggingface.co/api/datasets/AIencoder/llama-cpp-wheels
- Filtered for cp311-cp311-manylinux x86_64 .whl files and sorted them
- Returned llama_cpp_python version 0.3.9 wheels
- Listed 10 wheels with backends: openblas_avx512_fma_f16c_vnni_vbmi, openblas_avx512_fma_f16c_vnni_vbmi_bf16_amx, openblas_avx512_vnni, openblas_avx_f16c, openblas_avx_fma_f16c, openblas_basic, opencl, rpc, sycl, vulkan
- Command exit code 0, no errors

## Concepts
- Hugging Face API
- Python wheel
- llama.cpp
- manylinux
- SSH

_Importance: 4 · Confidence: 1_
