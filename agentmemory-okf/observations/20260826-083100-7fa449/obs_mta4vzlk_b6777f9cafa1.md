---
type: FileRead
title: Read Hermes config.yaml quick_commands and security settings
description: Lines 620-699 of /Users/davec/.hermes/config.yaml (1125 total lines)
resource: agentmemory://observation/obs_mta4vzlk_b6777f9cafa1
tags: ["Hermes config", "quick_commands", "YAML configuration", "agent automation scripts", "fileread"]
timestamp: 2026-08-26T13:32:50.550280+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

Read a truncated section of the Hermes YAML configuration showing quick_commands aliases that route to Python and bash automation scripts, plus security and cron settings. This reveals the agent's command dispatch mechanism and security posture. The read was truncated at line 699 of 1125, so more config remains unread.

## Facts
- File path: /Users/davec/.hermes/config.yaml, size 26827 bytes, 1125 total lines
- Read offset 620, limit 80; truncated at line 699, hint to use offset=700 to continue
- quick_commands defined: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, tq14, tq27, reset, tq08, tq-stop
- Commands map to Python scripts under ~/.hermes/skills/ and ~/.hermes/scripts/, and bash scripts under /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- hooks_auto_accept: false
- security: allow_private_urls=false, redact_secrets=true, tirith_enabled=true, tirith_path=tirith, tirith_timeout=5, tirith_fail_open=true, website_blocklist disabled, allow_lazy_installs=true
- cron provider empty; chronos portal_url=https://portal.nousresearch.com

## Concepts
- Hermes config
- quick_commands
- YAML configuration
- agent automation scripts

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
