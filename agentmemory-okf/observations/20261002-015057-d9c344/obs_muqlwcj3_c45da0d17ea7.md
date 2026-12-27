---
type: FileRead
title: Read profiler.py hardware profiling and model recommendation module
description: Hardware profiling helpers for imgtagplus-fork tagging backend selection
resource: agentmemory://observation/obs_muqlwcj3_c45da0d17ea7
tags: ["hardware profiling", "model recommendation", "CUDA MPS accelerator detection", "VRAM memory gating", "fileread"]
timestamp: 2026-10-02T06:53:01.932271+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

Read the profiler.py module which provides lightweight hardware profiling helpers for the imgtagplus-fork project. It defines available tagging/VLM models with memory requirements, detects system specs (RAM, CUDA/MPS accelerator, VRAM), recommends supported models based on available memory, and produces a UI-facing performance rating. This matters because it gates which backends the CLI and web UI can reasonably use on the current machine.

## Facts
- Defines AVAILABLE_MODELS dict with CLIP (~1GB RAM), Florence-2-base (~3GB), Florence-2-large (~6GB), each with id, name, description, min_ram_gb, type, and recommended fields
- get_system_specs() detects total/available RAM via psutil, accelerator via torch.cuda or Apple Silicon MPS (arm64 Darwin), and VRAM from CUDA device properties or unified memory on macOS
- get_model_recommendations() compares effective memory (VRAM for CUDA/MPS, available RAM for CPU) against each model's min_ram_gb and annotates results with supported flags and warnings
- get_profiler_summary() combines specs and model recommendations into a coarse UI-facing performance rating (e.g., "Excellent" for accelerator with >8GB VRAM)
- File content was truncated near the end of get_profiler_summary() around line 106

## Concepts
- hardware profiling
- model recommendation
- CUDA MPS accelerator detection
- VRAM memory gating

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py`

_Importance: 3 · Confidence: 1_
