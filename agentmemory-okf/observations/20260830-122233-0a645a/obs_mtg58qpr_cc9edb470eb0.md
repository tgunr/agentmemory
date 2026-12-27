---
type: CommandRun
title: Verify llama-cpp-python server deps on pve.local
description: starlette_context missing despite llama-cpp-python present
resource: agentmemory://observation/obs_mtg58qpr_cc9edb470eb0
tags: ["llama-cpp-python", "starlette_context", "missing dependency", "pip install --no-deps", "commandrun"]
timestamp: 2026-08-30T18:29:22.619648+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Attempted to ensure llama-cpp-python server extras were available on pve.local, but --no-deps skipped installing starlette_context. The import verification failed, confirming the server dependency is missing and needs a separate install without --no-deps or an explicit starlette_context install.

## Facts
- SSH target: pve.local, venv at ~/.hermes/hermes-agent/venv
- pip install llama-cpp-python[server]==0.3.9 ran with --no-deps
- llama-cpp-python 0.3.9 already satisfied in site-packages
- starlette_context not installed → ModuleNotFoundError during import check
- Verification command "import starlette_context, llama_cpp" failed

## Concepts
- llama-cpp-python
- starlette_context
- missing dependency
- pip install --no-deps

## Files
- `~/.hermes/hermes-agent/venv/lib/python3.11/site-packages`

_Importance: 5 · Confidence: 1_
