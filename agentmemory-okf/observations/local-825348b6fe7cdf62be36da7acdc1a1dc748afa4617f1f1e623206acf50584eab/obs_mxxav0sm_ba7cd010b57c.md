---
type: CommandRun
title: Enumerated FREEFALL_ environment variables across codebase
description: grep search in /Users/davec/Work/freefall/src/freefall for FREEFALL_* constants
resource: agentmemory://observation/obs_mxxav0sm_ba7cd010b57c
tags: ["environment variable configuration", "FREEFALL_ prefix constants", "codebase discovery", "commandrun"]
timestamp: 2026-12-21T13:17:34.534699+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal grep command enumerated all FREEFALL_* environment variable references across the Python source tree, revealing configuration constants for providers (fake, chatgpt), safety gates, MCP, Dexter point system, and core config. The search maps the surface area of environment-driven configuration in the freefall project.

## Facts
- Command: grep -rn "FREEFALL_[A-Z_]*" src/freefall --include=*.py -o | sort | uniq -c | sort -rn | head -40
- Exit code 0, no errors, duration 105ms
- FREEFALL_FAKE_SCRIPT_FILE appears 4 times in providers/fake.py
- FREEFALL_FAKE_CHUNK_MS, FREEFALL_FAKE_TTFT_MS, FREEFALL_FAKE_UNRELIABLE each appear 2 times in providers/fake.py
- FREEFALL_CODEX_BIN appears 4 times in providers/chatgpt.py
- FREEFALL_FAKE_DECIDE_MS and FREEFALL_FAKE_ANSWERS each appear 2 times in decide/fake.py
- config.py contains FREEFALL_DEXTER_URL, FREEFALL_POINTER, FREEFALL_POINTER_GUARD_BOX, FREEFALL_ENVS, FREEFALL_STT_EARLY, FREEFALL_DEXTER_ALLOW_CLEARTEXT
- mcp/__init__.py defines FREEFALL_PORT, FREEFALL_MCP_TOKEN, FREEFALL_POINTER
- safety/gate.py references FREEFALL_AGENT twice
- point/__init__.py defines FREEFALL_DEXTER_URL and FREEFALL_DEXTER_ALLOW_CLEARTEXT

## Concepts
- environment variable configuration
- FREEFALL_ prefix constants
- codebase discovery

## Files
- `src/freefall/config.py`
- `src/freefall/update.py`
- `src/freefall/server/dispatch.py`
- `src/freefall/server/__init__.py`
- `src/freefall/safety/gate.py`
- `src/freefall/safety/egress.py`
- `src/freefall/providers/fake.py`
- `src/freefall/providers/chatgpt.py`
- `src/freefall/point/dexter.py`
- `src/freefall/point/__init__.py`
- `src/freefall/mcp/__init__.py`
- `src/freefall/decide/fake.py`

_Importance: 4 · Confidence: 1_
