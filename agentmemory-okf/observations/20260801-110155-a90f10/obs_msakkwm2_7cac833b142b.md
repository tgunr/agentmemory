---
type: CommandRun
title: Symlinked Ollama model into llama cache and inspected llama-server flags
description: Set up ~/.cache/llama symlink to llama3.2-3b GGUF blob and listed relevant server CLI options
resource: agentmemory://observation/obs_msakkwm2_7cac833b142b
tags: ["llama-server CLI flags", "GGUF model symlink", "GPU layers (-ngl)", "context size (-c)", "model alias (-a)", "commandrun"]
timestamp: 2026-08-01T16:12:24.955828+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The user prepared a local GGUF model path by symlinking an existing Ollama model blob into ~/.cache/llama, then verified llama-server supports the flags needed to run it (context size, GPU layers, alias, host, port). This sets up model serving infrastructure for the llama3.2-3b model.

## Facts
- Created directory ~/.cache/llama
- Created symlink ~/.cache/llama/llama3.2-3b.gguf pointing to ~/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff
- llama-server flags confirmed: -c/--ctx-size, -ngl/--gpu-layers/--n-gpu-layers, -a/--alias, --host, --port (default port 8080)
- Command exit code was 0

## Concepts
- llama-server CLI flags
- GGUF model symlink
- GPU layers (-ngl)
- context size (-c)
- model alias (-a)

## Files
- `~/.cache/llama/llama3.2-3b.gguf`
- `~/.ollama/models/blobs/sha256-dde5aa3fc5ffc17176b5e8bdc82f587b24b2678c6c66101bf7da77af9f7ccdff`

_Importance: 5 · Confidence: 1_
