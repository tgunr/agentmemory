---
type: FileRead
title: Read Hermes config safety settings and quick commands
description: Lines 590-619 of /Users/davec/.hermes/profiles/systems/config.yaml (1022 lines total)
resource: agentmemory://observation/obs_mt9yl4ql_20b9412d14d8
tags: ["Hermes agent configuration", "shell command allowlist", "quick commands", "cron mode", "MCP reload confirmation", "YAML config", "fileread"]
timestamp: 2026-08-26T10:36:26.294580+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 3
confidence: 1
---
# Summary

The read exposed the Hermes agent configuration's shell safety policy and the registered quick commands. This matters because the manual mode, cron deny, and confirmation flags constrain how shell and MCP actions may run, while the quick commands map named shortcuts to Python scripts.

## Facts
- Safety block at lines 590-594: mode: manual, timeout: 60, cron_mode: deny, mcp_reload_confirm: true, destructive_slash_confirm: true
- command_allowlist permits shell execution via heredoc, shell command via -c/-lc flags, and script execution via -e/-c flags
- quick_commands defines exec entries: route (router.py), classify (classify.py), optimize (optimize.py), session-transfer (transfer_session.py with $1 $2 $3), and session-merge (session_move.py merge)
- Scripts referenced live under ~/.hermes/skills/autonomous-ai-agents/ and ~/.hermes/skills/rare/
- Read was partial: lines 590-619 shown, 403 lines remaining, file size 25897 bytes

## Concepts
- Hermes agent configuration
- shell command allowlist
- quick commands
- cron mode
- MCP reload confirmation
- YAML config

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 3 · Confidence: 1_
