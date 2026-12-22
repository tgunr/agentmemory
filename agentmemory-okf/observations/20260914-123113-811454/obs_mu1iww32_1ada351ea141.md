---
type: CommandRun
title: Verified Hermes venv executables on pve.local
description: SSH inspection of the hermes-agent virtual environment
resource: agentmemory://observation/obs_mu1iww32_1ada351ea141
tags: ["SSH command execution", "Python virtual environment", "Hermes agent runtime", "symlink resolution", "commandrun"]
timestamp: 2026-09-14T17:35:14.020422+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 2
confidence: 1
---
# Summary

An SSH command checked whether the Hermes CLI and Python executables exist in the local virtual environment. Both paths are present, confirming the venv is usable and its Python interpreter points into a specific generation-specific runtime build.

## Facts
- Command ran successfully on pve.local via ssh with exit code 0.
- /home/davec/.hermes/hermes-agent/venv/bin/hermes exists and is executable, owned by davec:davec, size 361 bytes, dated Sep 12 23:03, with permissions -rwx--x--x.
- /home/davec/.hermes/hermes-agent/venv/bin/python is a symlink to /home/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1787903117-1524346-4e34a3a8/cpython-3.11-linux-x86_64-gnu/bin/python3.11.

## Concepts
- SSH command execution
- Python virtual environment
- Hermes agent runtime
- symlink resolution

## Files
- `/home/davec/.hermes/hermes-agent/venv/bin/hermes`
- `/home/davec/.hermes/hermes-agent/venv/bin/python`
- `/home/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1787903117-1524346-4e34a3a8/cpython-3.11-linux-x86_64-gnu/bin/python3.11`

_Importance: 2 · Confidence: 1_
