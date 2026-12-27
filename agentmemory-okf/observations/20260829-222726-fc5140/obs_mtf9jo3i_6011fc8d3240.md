---
type: CommandRun
title: Diagnose Hermes serve/gateway processes and active profile
description: Ran ps, pgrep, ls, and grep to find running hermes processes, their --profile args, active profile markers, and config references
resource: agentmemory://observation/obs_mtf9jo3i_6011fc8d3240
tags: ["Hermes gateway profile management", "process inspection with ps and pgrep", "active profile marker file", "commandrun"]
timestamp: 2026-08-30T03:42:04.729856+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Ran a multi-part diagnostic to locate any running Hermes serve or gateway processes, identify their --profile arguments, check for active profile indicator files, and search config files for active profile references. The output was truncated, and the only clearly visible process was a VS Code sleep process, so no hermes process or active profile was confirmed from this observation.

## Facts
- Command executed from working directory /Users/davec/.hermes as user davec
- Searched for hermes serve/gateway processes using pgrep -f "serve --host" and ps -E greps
- Checked ~/.hermes/profiles/ directory and ~/.hermes/active_profile* / ~/.hermes/.active* marker files
- Grep'd ~/.hermes/config.yaml and ~/.hermes/profiles/default/config.yaml for active_profile, current_profile, and active
- Visible process PID 21636 is a sleep command (VS Code related), not a hermes serve/gateway process
- Command output was truncated; no definitive hermes process or active profile result visible

## Concepts
- Hermes gateway profile management
- process inspection with ps and pgrep
- active profile marker file

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/`

_Importance: 4 · Confidence: 1_
