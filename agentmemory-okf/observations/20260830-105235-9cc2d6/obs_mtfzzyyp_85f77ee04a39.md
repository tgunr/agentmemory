---
type: file_write
title: Create _hermes_home.py fallback module for skill scripts
description: Wrote standalone get_hermes_home() resolver at classify/scripts/_hermes_home.py
resource: agentmemory://observation/obs_mtfzzyyp_85f77ee04a39
tags: ["environment variable fallback", "HERMES_HOME resolution", "standalone skill script execution", "file_write"]
timestamp: 2026-08-30T16:02:35.327028+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A new Python utility module was written to provide the get_hermes_home() contract for standalone skill scripts that cannot import hermes_constants. It uses the constants package when available and otherwise resolves HERMES_HOME from the environment or defaults to ~/.hermes, ensuring profile resolution works in CI and nix contexts.

## Facts
- Path: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py
- Bytes written: 836; directories created: true; verified: true; lint status: ok
- Module tries hermes_constants.get_hermes_home first, falls back to HERMES_HOME env var or ~/.hermes default
- Intended for skill scripts running outside Hermes process (system Python, nix env, CI)

## Concepts
- environment variable fallback
- HERMES_HOME resolution
- standalone skill script execution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/_hermes_home.py`

_Importance: 5 · Confidence: 1_
