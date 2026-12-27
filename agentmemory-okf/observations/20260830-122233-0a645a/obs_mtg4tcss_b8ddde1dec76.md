---
type: CommandRun
title: Failed llama_cpp_python wheel install on pve.local
description: SSH command to install wheel and verify llama-server entrypoint
resource: agentmemory://observation/obs_mtg4tcss_b8ddde1dec76
tags: ["Python virtual environment", "pip wheel installation", "llama_cpp", "llama-server entrypoint", "commandrun"]
timestamp: 2026-08-30T18:17:24.743923+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command attempted to install a llama_cpp_python wheel into a virtualenv on pve.local using pip with --no-index --no-deps. The installation failed because user site-packages are not visible in the virtualenv. The subsequent verification step also failed because the llama-server entrypoint binary does not exist at the expected path.

## Facts
- Target host: pve.local
- Virtualenv path: /home/davec/.hermes/hermes-agent/venv/
- Wheel file: llama_cpp_python-0.3.9+openblas_avx_f16c-cp311-cp311-manylinux_2_31_x86_64.whl
- Python target: cp311
- Install error: "Can not perform a '--user' install. User site-packages are not visible in this virtualenv."
- llama-server binary not found at ~/.hermes/hermes-agent/venv/bin/llama-server
- Exit code was 0 despite installation failure

## Concepts
- Python virtual environment
- pip wheel installation
- llama_cpp
- llama-server entrypoint

## Files
- `/tmp/llama_cpp_python-0.3.9+openblas_avx_f16c-cp311-cp311-manylinux_2_31_x86_64.whl`
- `/home/davec/.hermes/hermes-agent/venv/bin/llama-server`

_Importance: 5 · Confidence: 1_
