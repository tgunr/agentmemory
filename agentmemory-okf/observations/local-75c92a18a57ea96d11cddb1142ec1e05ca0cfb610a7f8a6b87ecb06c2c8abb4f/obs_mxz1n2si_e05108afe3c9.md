---
type: CommandRun
title: Inspected Hermes profiles and config.yaml structure
description: Terminal command listing profiles and dumping config top-level keys plus delegation/kanban subkeys
resource: agentmemory://observation/obs_mxz1n2si_e05108afe3c9
tags: ["Hermes configuration", "profile management", "YAML config inspection", "agent delegation settings", "kanban settings", "commandrun"]
timestamp: 2026-12-22T18:34:59.682736+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command listed available Hermes profiles and used a Python heredoc to parse ~/.hermes/config.yaml, printing top-level keys and the subkeys for delegation and kanban sections. The command succeeded and was auto-approved under a previously saved always-approval rule. This matters because it reveals the Hermes configuration schema, profile inventory, and delegation/kanban settings relevant to agent orchestration.

## Facts
- Command ran for 3237 ms with exit code 0 and no error
- Hermes profiles found: ctc, default, free, systems
- Config file path: ~/.hermes/config.yaml
- Config top-level keys include agent, delegation, kanban, model, providers, sessions, tools, webapp, and many others
- Delegation subkeys: api_key, api_mode, base_url, child_timeout_seconds, inherit_mcp_toolsets, max_concurrent_children, max_spawn_depth, model, orchestrator_enabled, provider, reasoning_effort, subagent_auto_approve
- Kanban subkeys: max_spawn, auto_decompose, auto_decompose_per_tick, default_assignee, dispatch_in_gateway, dispatch_interval_seconds, dispatch_stale_timeout_seconds, failure_limit, max_in_progress, orchestrator_profile, worker_log_backup_count, worker_log_rotate_bytes
- Command was flagged for script execution via heredoc and auto-approved by a saved 'always' approval

## Concepts
- Hermes configuration
- profile management
- YAML config inspection
- agent delegation settings
- kanban settings

## Files
- `~/.hermes/profiles/`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
