---
type: CommandRun
title: Himalaya envelope list fails with unexpected argument error
description: Terminal command attempting to list Gmail envelopes by date
resource: agentmemory://observation/obs_mxx83ksv_2dcec0e7eb50
tags: ["Himalaya CLI", "email CLI", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T12:00:14.863733+00:00
source: agentmemory
session_id: local-fe990c4b607c614236b24d73af35fea6da65034496e0e56c727cc9b0becaf8fb
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes from a Gmail account using the Himalaya CLI, attempting to filter by date 2026-12-21. The command failed because himalaya envelope list does not accept a positional date argument, producing a usage error. The terminal tool itself reported success since the pipeline exited with code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-21 2>&gt;1 | tail -40
- Error output: "error: unexpected argument 'date' found"
- himalaya envelope list does not accept a positional date argument
- Terminal tool status: ok, is_error: false, exit_code: 0
- Account specified in command: gmail

## Concepts
- Himalaya CLI
- email CLI
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
