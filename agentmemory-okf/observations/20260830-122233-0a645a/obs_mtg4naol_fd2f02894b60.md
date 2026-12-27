---
type: discovery
title: Listed precompiled llama.cpp artifacts on Hugging Face via pve.local
description: SSH to pve.local, queried HF API for unsloth/precompiled_llama_cpp siblings
resource: agentmemory://observation/obs_mtg4naol_fd2f02894b60
tags: ["Hugging Face API dataset listing", "precompiled llama.cpp binaries", "SSH remote command execution", "discovery"]
timestamp: 2026-08-30T18:12:42.064614+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

Discovered available precompiled llama.cpp binary artifacts in the unsloth/precompiled_llama_cpp Hugging Face dataset by remotely querying its API from pve.local. The listing reveals GPU-tuned zip packages alongside generic metadata files, which may inform local deployment or download choices.

## Facts
- Command executed over SSH to pve.local using curl against https://huggingface.co/api/datasets/unsloth/precompiled_llama_cpp
- 8 siblings listed: .gitattributes, NVIDIA-A100-SXM4-40GB-CPU.zip, NVIDIA-A100-SXM4-40GB-V12-5-82.zip, NVIDIA-L4-CPU.zip, NVIDIA-L4-V12-5-82.zip, README.md, Tesla-T4-CPU.zip, Tesla-T4-V12-5-82.zip
- All file sizes reported as None; exit code 0, no error
- Artifacts include GPU-specific builds for NVIDIA A100, L4, and Tesla T4 with CPU and V12-5-82 variants

## Concepts
- Hugging Face API dataset listing
- precompiled llama.cpp binaries
- SSH remote command execution

## Files
- `unsloth/precompiled_llama_cpp`

_Importance: 3 · Confidence: 1_
