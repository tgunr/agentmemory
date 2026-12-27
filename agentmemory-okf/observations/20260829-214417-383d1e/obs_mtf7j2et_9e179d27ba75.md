---
type: CommandRun
title: Hermes CLI quick command list returned empty
description: Ran from ~/.hermes to enumerate available hermes commands
resource: agentmemory://observation/obs_mtf7j2et_9e179d27ba75
tags: ["Hermes CLI", "command enumeration", "quick-command list", "commandrun"]
timestamp: 2026-08-30T02:45:37.394379+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

Attempted to enumerate Hermes CLI quick commands using two subcommands. Both commands exited successfully but returned empty output, indicating either no commands are configured or these subcommands are not supported in this Hermes version.

## Facts
- Command executed: cd ~/.hermes; hermes quick-command list 2>/dev/null | head -40; hermes commands 2>/dev/null | head -20
- Both hermes quick-command list and hermes commands produced no visible output
- Exit code was 0 with no error reported
- No quick commands or command listings were found for the hermes CLI

## Concepts
- Hermes CLI
- command enumeration
- quick-command list

## Files
- `~/.hermes`

_Importance: 3 · Confidence: 1_
