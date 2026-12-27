---
type: CommandRun
title: Downloaded llama-cpp-python wheel via HF CDN on pve.local
description: SSH to pve.local; curl fetched 4MB wheel to /tmp in ~2.3s
resource: agentmemory://observation/obs_mtg4t7r1_2d100a5e46e4
tags: ["llama-cpp-python", "Python wheel installation", "Hugging Face CDN download", "OpenBLAS AVX F16C", "SSH remote command execution", "commandrun"]
timestamp: 2026-08-30T18:17:18.201048+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on pve.local to download a prebuilt llama-cpp-python 0.3.9 wheel (OpenBLAS, AVX/F16C, cp311, manylinux) from the AIencoder Hugging Face dataset CDN. The curl request returned HTTP 200 with 4,074,826 bytes in about 2.3 seconds, and the file was saved to /tmp. This is likely preparation for installing llama-cpp-python bindings on the Proxmox VE host.

## Facts
- Host: pve.local
- Wheel: llama_cpp_python-0.3.9+openblas_avx_f16c-cp311-cp311-manylinux_2_31_x86_64.whl
- Source URL: https://huggingface.co/datasets/AIencoder/llama-cpp-wheels/resolve/main/<wheel>
- Destination: /tmp on remote host
- HTTP status: 200, size: 4074826 bytes (~4MB)
- Download time: 2.297s total
- Exit code: 0, no error

## Concepts
- llama-cpp-python
- Python wheel installation
- Hugging Face CDN download
- OpenBLAS AVX F16C
- SSH remote command execution

## Files
- `/tmp/llama_cpp_python-0.3.9+openblas_avx_f16c-cp311-cp311-manylinux_2_31_x86_64.whl`

_Importance: 5 · Confidence: 1_
