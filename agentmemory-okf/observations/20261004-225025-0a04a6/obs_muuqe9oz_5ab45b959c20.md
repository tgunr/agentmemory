---
type: file_write
title: Decisive bootstrap interpreter probe script written
description: Testing which Python interpreter serves bootstrap.py under launchd
resource: agentmemory://observation/obs_muuqe9oz_5ab45b959c20
tags: ["Python interpreter probing", "bootstrap server binding", "launchd", "venv", "pyenv", "subprocess process management", "file_write"]
timestamp: 2026-10-05T04:10:01.233085+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A decisive probe script was created to determine which Python interpreter can bind and serve the Hermes webui bootstrap.py under launchd without a shell wrapper. It spawns each candidate on incrementing scratch ports, checks the /health endpoint, then terminates the process, logging outcomes to JSON. This isolates interpreter binding issues in the deployment stack.

## Facts
- Wrote 3737-byte probe script to /private/tmp/hermes-boot-probe.py, verified with lint status ok
- Tests 5 Python interpreters: plist-venv-3.13, agent-venv-3.11, webui-local-venv, pyenv-3.13-base, pyenv-3.12-base
- Each candidate runs /Users/davec/hermes-webui/bootstrap.py --no-browser on scratch ports starting at 8890
- Polls /health endpoint with 40s timeout per candidate, then kills the process group via start_new_session and killpg
- Results written to PROBE_OUT env var or /tmp/hermes-boot-result.json as JSON

## Concepts
- Python interpreter probing
- bootstrap server binding
- launchd
- venv
- pyenv
- subprocess process management

## Files
- `/private/tmp/hermes-boot-probe.py`

_Importance: 5 · Confidence: 1_
