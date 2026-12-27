---
type: CommandRun
title: Background build of llama-cpp-python 0.3.9 (CPU/AVX2) on pve.local
description: Source build via SSH with CMake, 28 parallel jobs
resource: agentmemory://observation/obs_mtg54rpp_8bb6c6657fe2
tags: ["llama-cpp-python", "CMake source build", "CPU inference AVX2", "pip force-reinstall", "commandrun"]
timestamp: 2026-08-30T18:26:17.288047+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background SSH session on pve.local is uninstalling and rebuilding llama-cpp-python 0.3.9 from source with CPU-only AVX2 optimizations (no CUDA, static libs, Release mode) using 28 parallel jobs. Build output is logged to /tmp/lcpp_build2.log and the process is monitored for success or error patterns.

## Facts
- Remote host pve.local, venv ~/.hermes/hermes-agent/venv
- Uninstalls then force-reinstalls llama-cpp-python==0.3.9 from source (no binary, no deps)
- Build flags: GGML_CPU=ON, GGML_AVX2=ON, GGML_CUDA=OFF, BUILD_SHARED_LIBS=OFF, CMAKE_BUILD_TYPE=Release
- FORCE_CMAKE=1, MAX_JOBS=28, output teed to /tmp/lcpp_build2.log
- Background process started: session_id proc_cbb09c3e40ba, pid 3502, exit_code 0
- Watch patterns registered for "Successfully installed" and "error"

## Concepts
- llama-cpp-python
- CMake source build
- CPU inference AVX2
- pip force-reinstall

## Files
- `/tmp/lcpp_build2.log`

_Importance: 5 · Confidence: 1_
