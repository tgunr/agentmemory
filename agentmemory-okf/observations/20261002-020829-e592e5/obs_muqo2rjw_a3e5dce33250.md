---
type: CommandRun
title: Inspected Hermes kanban board and root model config
description: Read default kanban board.json and config.yaml kanban/model sections
resource: agentmemory://observation/obs_muqo2rjw_a3e5dce33250
tags: ["Hermes kanban configuration", "kanban board defaults", "model gateway routing", "agent dispatch settings", "commandrun"]
timestamp: 2026-10-02T07:54:00.570118+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The terminal command inspected the Hermes default kanban board and the root config's kanban/model settings. These details establish the active board workspace, dispatch limits, and model routing for the agent. The command succeeded cleanly.

## Facts
- board.json slug is "default", name "Default", archived false, project_id "p_770c6748".
- board.json default_workdir is "/Users/davec/Work/spotlights/DXF"; created_at is 1790607391.
- Root kanban config sets auto_decompose true and auto_decompose_per_tick 3.
- Root kanban config sets dispatch_in_gateway true, dispatch_interval_seconds 60, dispatch_stale_timeout_seconds 14400, failure_limit 1, max_in_progress 1.
- Remaining kanban values: default_assignee empty string, orchestrator_profile empty string, worker_log_backup_count 1, worker_log_rotate_bytes 2097152.
- Root model uses provider "kilocode", base_url "https://api.kilo.ai/api/gateway", default "kilo-auto/efficient", and ollama_num_ctx 65536.
- Command exited 0 with no error.

## Concepts
- Hermes kanban configuration
- kanban board defaults
- model gateway routing
- agent dispatch settings

## Files
- `~/.hermes/kanban/boards/default/board.json`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
