---
type: CommandRun
title: llama.cpp download via SSH returned empty 0-byte file
description: ssh pve.local fetch_parallel.py downloaded master.tar.gz with size=0
resource: agentmemory://observation/obs_mtg46432_cba8dc3118cc
tags: ["SSH remote command execution", "llama.cpp", "GitHub archive tarball download", "fetch_parallel.py", "empty file download failure", "commandrun"]
timestamp: 2026-08-30T17:59:20.362193+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A process waited for an SSH session to pve.local to complete. The command removed any prior ~/llama.cpp directory and attempted to fetch the llama.cpp master branch tarball via fetch_parallel.py. Although the process exited with code 0, the resulting tarball is 0 bytes, indicating the download did not actually retrieve content.

## Facts
- Executed over SSH on host pve.local with exit code 0
- Command removed existing ~/llama.cpp directory before download
- Used fetch_parallel.py to download https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz
- Output written to /tmp/llamacpp.tar.gz and log to /tmp/fetch.log
- Download reported size=0 bytes despite expected non-zero size; headers showed total size 0

## Concepts
- SSH remote command execution
- llama.cpp
- GitHub archive tarball download
- fetch_parallel.py
- empty file download failure

## Files
- `/tmp/llamacpp.tar.gz`
- `/tmp/fetch.log`
- `~/llama.cpp`

_Importance: 4 · Confidence: 1_
