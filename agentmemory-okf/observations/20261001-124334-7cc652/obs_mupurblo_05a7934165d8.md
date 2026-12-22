---
type: CommandRun
title: Terminal command blocked due to zero-width characters
description: Security scan prevented virtual environment discovery in user home directories
resource: agentmemory://observation/obs_mupurblo_05a7934165d8
tags: ["security scan", "zero-width characters", "command blocking", "virtual environment discovery", "single-query mode", "commandrun"]
timestamp: 2026-10-01T18:13:17.817420+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A terminal command searching for Python virtual environments across multiple user directory paths was blocked by a security scan. The scan flagged invisible zero-width characters in the command content as a potential obfuscation technique. Because the system runs in single-query mode without a user present to approve, the command was automatically rejected with instructions to modify config.yaml to permit such commands.

## Facts
- Command attempted: ls /Users/davec/.venvs 2>/dev/null; ls -d /Users/davec/*/.venv 2>/dev/null; ls -d /Users/davec/Desktop/*/.venv 2>/dev/null
- Blocked by CRITICAL security scan for zero-width characters that could obfuscate URLs or commands
- Exit code: -1, status: blocked
- Single-query mode has no user present to approve dangerous commands
- To allow dangerous commands, set approvals.single_query_mode: approve in config.yaml

## Concepts
- security scan
- zero-width characters
- command blocking
- virtual environment discovery
- single-query mode

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
