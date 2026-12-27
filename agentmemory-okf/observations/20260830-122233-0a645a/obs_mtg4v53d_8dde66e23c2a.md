---
type: CommandRun
title: Installed libopenblas0 via apt on pve.local
description: SSH command checked wheel and system for libopenblas, then installed missing dependency
resource: agentmemory://observation/obs_mtg4v53d_8dde66e23c2a
tags: ["libopenblas", "apt package installation", "llama.cpp", "BLAS library", "commandrun"]
timestamp: 2026-08-30T18:18:48.068773+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The agent probed remote host pve.local for libopenblas availability, finding it absent both in the llama_cpp wheel lib directory and the system library cache. It then installed libopenblas0 via apt-get from the Debian mirror, completing successfully with exit code 0 and registering an alternatives symlink, likely to satisfy BLAS requirements for llama.cpp.

## Facts
- Executed via SSH to pve.local
- No libopenblas found in ~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/lib/
- No system libopenblas found via ldconfig -p
- apt-get available at /usr/bin/apt-get
- Installed libopenblas0:amd64 version 0.3.21+ds-4 successfully
- apt created alternatives symlink alternatives/libopenblas.so.0-x86_64-linux-gnu; exit code 0

## Concepts
- libopenblas
- apt package installation
- llama.cpp
- BLAS library

## Files
- `~/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/lib/`

_Importance: 5 · Confidence: 1_
