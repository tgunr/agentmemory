---
type: CommandRun
title: Inspect llama serve env and LLAMA_CACHE lookup
description: Checking which cache directory the running llama-server uses for cached models
resource: agentmemory://observation/obs_msal1z87_245acbe9b398
tags: ["LLAMA_CACHE environment variable", "llama.cpp cached models", "llama-server models preset", "cache directory resolution", "process environment inspection", "commandrun"]
timestamp: 2026-08-01T16:25:41.518965+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The llama server is running with LLAMA_CACHE pointed at /tmp/llama-empty-cache rather than the default ~/Library/Caches/llama.cpp, which explains why the default cache directory appears empty. Source inspection of common.cpp confirms the LLAMA_CACHE environment variable takes precedence in the cache directory resolution logic.

## Facts
- Running process is /opt/homebrew/bin/llama with args including --models-preset, a path ending in Support/Llama/models.ini, /tmp/llama-server.log, and --models-max
- Environment of the running llama serve process includes LLAMA_CACHE=/tmp/llama-empty-cache
- Other env vars visible: HERMES_REAL_HOME=/Users/davec, HOMEBREW_NO_ANALYTICS=1, _CONDA_ROOT=/opt/homebrew/Caskroom/miniconda/base
- Default cache location when LLAMA_CACHE is unset: ~/Library/Caches/llama.cpp (listing returned nothing, directory likely absent/empty)
- /Volumes/AI/llama.cpp/common/common.cpp:898-899 shows cache_directory is overridden when getenv("LLAMA_CACHE") is set
- Command exited with code 0

## Concepts
- LLAMA_CACHE environment variable
- llama.cpp cached models
- llama-server models preset
- cache directory resolution
- process environment inspection

## Files
- `/Volumes/AI/llama.cpp/common/common.cpp`
- `/tmp/llama-server.log`
- `/tmp/llama-empty-cache`

_Importance: 5 · Confidence: 1_
