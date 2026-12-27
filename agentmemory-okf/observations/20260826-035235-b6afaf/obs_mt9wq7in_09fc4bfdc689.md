---
type: CommandRun
title: Search for uplauncher timed out
description: System-wide search for uplauncher executable/references exceeded 180s limit
resource: agentmemory://observation/obs_mt9wq7in_09fc4bfdc689
tags: ["uplauncher", "command timeout", "executable discovery", "commandrun"]
timestamp: 2026-08-26T09:44:23.949405+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

An attempt to locate uplauncher anywhere on the system timed out after 180 seconds. The broad find across /Users/davec was too slow. Partial results show uplauncher is not present in the Hermes bin directories, nor installed via brew, npm, or pip. The search needs to be narrowed or run in the background.

## Facts
- Command: find /Users/davec -name "*uplauncher*" plus checks of bin dirs, brew, npm, pip, and .md files
- Exit code 124: command timed out after 180 seconds
- /Users/davec/.hermes/profiles/ollama/bin/ contains: tirith, uv, uvx (no uplauncher)
- /Users/davec/.hermes/bin/ contains: tirith, uv, uvx (no uplauncher)
- brew list grep -i uplauncher: not found
- npm list -g grep -i uplauncher: not found
- pip list grep -i uplauncher: not found
- Full filesystem find and .md grep did not complete due to timeout

## Concepts
- uplauncher
- command timeout
- executable discovery

## Files
- `/Users/davec/.hermes/profiles/ollama/bin/`
- `/Users/davec/.hermes/bin/`

_Importance: 4 · Confidence: 1_
