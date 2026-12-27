---
type: CommandRun
title: Rebuild llama-cpp-python 0.3.9 CPU-only on pve.local
description: SSH remote build with AVX2, no CUDA, force cmake
resource: agentmemory://observation/obs_mtg57t59_ffbdfefff7fb
tags: ["llama-cpp-python", "CPU-only build", "AVX2", "pip wheel build", "commandrun"]
timestamp: 2026-08-30T18:28:39.112517+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote rebuild of llama-cpp-python 0.3.9 was performed on pve.local, compiling CPU-only with AVX2 enabled and CUDA disabled. The build completed successfully and the package was reinstalled. The pip uninstall step's --no-user flag was unsupported but did not block installation.

## Facts
- SSH target: pve.local, working dir /tmp, venv at ~/.hermes/hermes-agent/venv/bin/activate
- pip uninstall --no-user failed with "no such option: --no-user", but install proceeded anyway
- Built llama-cpp-python==0.3.9 from source (cached tarball 67.9 MB) with CMAKE_ARGS: GGML_CPU=ON, GGML_AVX2=ON, GGML_CUDA=OFF, BUILD_SHARED_LIBS=OFF, CMAKE_BUILD_TYPE=Release
- FORCE_CMAKE=1, MAX_JOBS=28, --no-binary :all:, --no-deps, --force-reinstall
- Wheel built successfully: llama_cpp_python-0.3.9-cp311-cp311-linux_x86_64.whl (4.0 MB), installed successfully
- Wait timeout requested 300s clamped to 180s configured limit; process exited 0

## Concepts
- llama-cpp-python
- CPU-only build
- AVX2
- pip wheel build

## Files
- `/tmp/lcpp_build2.log`

_Importance: 5 · Confidence: 1_
