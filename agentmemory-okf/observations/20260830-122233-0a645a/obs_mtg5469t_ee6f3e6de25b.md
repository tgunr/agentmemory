---
type: CommandRun
title: Build llama-cpp-python 0.3.9 from source on pve.local
description: Background SSH build with CPU-only AVX2 flags
resource: agentmemory://observation/obs_mtg5469t_ee6f3e6de25b
tags: ["llama-cpp-python build", "CMake source build", "CPU-only inference", "commandrun"]
timestamp: 2026-08-30T18:25:49.500842+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background build of llama-cpp-python 0.3.9 was started on the remote pve.local host. It compiles from source with CPU-only optimizations (AVX2 enabled, CUDA disabled) using 28 parallel jobs. The process is being monitored for success or error patterns.

## Facts
- Command runs on pve.local via SSH, working directory /tmp
- Activates hermes-agent venv at ~/.hermes/hermes-agent/venv
- Builds llama-cpp-python==0.3.9 from source (no binary, no deps)
- CMAKE_ARGS: GGML_CPU=ON, GGML_AVX2=ON, GGML_CUDA=OFF, BUILD_SHARED_LIBS=OFF, CMAKE_BUILD_TYPE=Release
- FORCE_CMAKE=1, MAX_JOBS=28 for parallel compilation
- Output tee'd to /tmp/lcpp_build.log, tail -30 shown
- Background process started, pid 99428, session proc_83650b3e8061
- Watch patterns: "Successfully installed", "error"

## Concepts
- llama-cpp-python build
- CMake source build
- CPU-only inference

## Files
- `/tmp/lcpp_build.log`

_Importance: 5 · Confidence: 1_
