---
type: FileRead
title: Read profiler.py hardware profiling helpers
description: imgtagplus fork source inspection
resource: agentmemory://observation/obs_muqlyfqp_6debfdb89924
tags: ["hardware profiling", "model recommendations", "CUDA/MPS/CPU acceleration", "memory gating", "fileread"]
timestamp: 2026-10-02T06:54:39.403989+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

Read the profiler.py module which provides lightweight hardware profiling and model recommendation helpers for both CLI and web UI. It defines available tagging/VLM models with minimum memory requirements, detects system specs including accelerator type, and recommends models based on available VRAM or RAM. This matters because it controls which backends are offered to users based on their machine's capabilities.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py
- Defines AVAILABLE_MODELS: clip (~1GB RAM), florence-2-base (~3GB), florence-2-large (~6GB)
- get_system_specs() detects RAM, accelerator (cpu/cuda/mps), and VRAM using psutil, torch, platform
- get_model_recommendations() gates model support by effective memory (VRAM for cuda/mps, available RAM for cpu)
- get_profiler_summary() combines specs and model support into a coarse UI-facing performance rating
- Apple Silicon (arm64 Darwin) uses unified memory, setting vram_gb equal to total_ram_gb

## Concepts
- hardware profiling
- model recommendations
- CUDA/MPS/CPU acceleration
- memory gating

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/profiler.py`

_Importance: 3 · Confidence: 1_
