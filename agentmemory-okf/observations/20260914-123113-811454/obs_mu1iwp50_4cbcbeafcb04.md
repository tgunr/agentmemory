---
type: CommandRun
title: Checked Hermes venv Python paths over SSH
description: Diagnostic on pve.local found the ai/hermes-agent venv missing but a .hermes/hermes-agent Python symlink present
resource: agentmemory://observation/obs_mu1iwp50_4cbcbeafcb04
tags: ["Python virtual environment", "symbolic link", "Hermes agent runtime", "SSH command execution", "CPython 3.11", "commandrun"]
timestamp: 2026-09-14T17:35:05.020800+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 2
confidence: 1
---
# Summary

A remote SSH diagnostic checked for Hermes-agent Python executables in two venv locations. The ai/hermes-agent path is absent, while the .hermes/hermes-agent venv exposes a Python 3.11 symlink through a generation-specific runtime path. This suggests the active Hermes runtime is not using the expected ai/hermes-agent venv.

## Facts
- On pve.local, /home/davec/ai/hermes-agent/venv/bin/python and /home/davec/ai/hermes-agent/venv/bin/python3 do not exist.
- /home/davec/.hermes/hermes-agent/venv/bin/python exists as a symlink to /home/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1787903117-1524346-4e34a3a8/cpython-3.11-linux-x86_64-gnu/bin/python3.11.
- The file command on /home/davec/ai/hermes-agent/venv/bin/python failed with a no-such-file error.
- The SSH command returned exit_code 0 despite the missing paths.

## Concepts
- Python virtual environment
- symbolic link
- Hermes agent runtime
- SSH command execution
- CPython 3.11

## Files
- `/home/davec/ai/hermes-agent/venv/bin/python`
- `/home/davec/ai/hermes-agent/venv/bin/python3`
- `/home/davec/.hermes/hermes-agent/venv/bin/python`
- `/home/davec/.hermes/hermes-agent/.hermes-runtime/python/generation-1787903117-1524346-4e34a3a8/cpython-3.11-linux-x86_64-gnu/bin/python3.11`

_Importance: 2 · Confidence: 1_
