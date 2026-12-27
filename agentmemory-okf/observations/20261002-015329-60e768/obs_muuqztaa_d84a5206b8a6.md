---
type: FileRead
title: Read quick-command-integration.md lines 33-40
description: Session-transfer skill quick command YAML example
resource: agentmemory://observation/obs_muuqztaa_d84a5206b8a6
tags: ["quick commands", "session transfer", "YAML configuration", "fileread"]
timestamp: 2026-10-05T04:26:46.398909+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

The read displayed part of the skill's quick-command integration reference, showing the exact YAML registration for invoking the session transfer script with all arguments. It also documents the alternative "$1" form for a single combined argument string.

## Facts
- File: /Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md
- Lines 33-40 show a quick_commands entry for session-transfer.
- The command runs python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@".
- The entry type is exec.
- Note: if only one combined arg string is needed, use "$1".

## Concepts
- quick commands
- session transfer
- YAML configuration

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 2 · Confidence: 1_
