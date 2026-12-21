---
type: CommandRun
title: Listed ~/.hermes/scripts for memory/AM-related scripts
description: Python heredoc scanned script filenames and returned matching entries.
resource: agentmemory://observation/obs_mu0z45o8_b67fdbe5a30a
tags: ["Python filesystem listing", "Hermes scripts", "memory tooling", "script inventory", "commandrun"]
timestamp: 2026-09-14T08:21:00.726446+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260914_031721
importance: 2
confidence: 1
---
# Summary

The agent inspected local Hermes helper scripts to identify memory-related tooling. The listing showed several Python and shell helpers, though one filename was truncated in the output.

## Facts
- Ran a python3 heredoc using os.path.expanduser('~/.hermes/scripts') and os.listdir, printing basenames containing 'am', 'basic', or 'memory' case-insensitively.
- Command exited with code 0 and no error output.
- Returned entries: okf_to_agentmemory.py, am.py, swap-llamacpp-model.sh, ollama-switch.sh, and am_to_...mory.py as displayed.
- swap-llamacpp-model.sh and ollama-switch.sh matched because their filenames contain the substring 'am'.

## Concepts
- Python filesystem listing
- Hermes scripts
- memory tooling
- script inventory

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/swap-llamacpp-model.sh`
- `~/.hermes/scripts/ollama-switch.sh`

_Importance: 2 · Confidence: 1_
