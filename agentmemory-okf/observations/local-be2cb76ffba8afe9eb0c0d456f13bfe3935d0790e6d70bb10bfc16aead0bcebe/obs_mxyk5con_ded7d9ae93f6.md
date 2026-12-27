---
type: CommandRun
title: Checked running hermes/kanban/gateway processes
description: ps aux filtered for hermes-related processes
resource: agentmemory://observation/obs_mxyk5con_ded7d9ae93f6
tags: ["process monitoring", "hermes agent", "terminal command", "commandrun"]
timestamp: 2026-12-22T10:25:19.223337+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to list running processes matching hermes, kanban, or gateway. Found three active hermes-related processes including a Python interpreter, a process supervisor shell script, and a kernel runner script. The command completed successfully with no errors, confirming the hermes agent infrastructure is running.

## Facts
- Command executed: ps aux | grep -iE \"hermes|kanban|gateway\" | grep -v grep | cut -c1-260
- Exit code: 0, status: ok, duration: 306ms
- Three processes matched: hermes python interpreter, process_supervisor.sh, and hermes_kernel_runner.py
- All processes owned by user davec
- Python interpreter path: /home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3
- Process supervisor path: /home/davec/.hermes/hermes-agent/hermes_cli/process_supervisor.sh
- Kernel runner path: /home/davec/.hermes/cache/scratch/hermes_kernel_o_dsfkik/hermes_kernel_runner.py

## Concepts
- process monitoring
- hermes agent
- terminal command

## Files
- `/home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3`
- `/home/davec/.hermes/hermes-agent/hermes_cli/process_supervisor.sh`
- `/home/davec/.hermes/cache/scratch/hermes_kernel_o_dsfkik/hermes_kernel_runner.py`

_Importance: 3 · Confidence: 1_
