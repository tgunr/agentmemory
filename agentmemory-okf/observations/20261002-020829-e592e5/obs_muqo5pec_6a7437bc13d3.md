---
type: CommandRun
title: Inspected Ollama providers and root kanban config
description: Checked ~/.hermes profile config and root config.yaml for kilocode provider and kanban settings
resource: agentmemory://observation/obs_muqo5pec_6a7437bc13d3
tags: ["Ollama provider configuration", "kanban orchestration", "YAML configuration", "commandrun"]
timestamp: 2026-10-02T07:56:17.746033+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The command inspected configuration under ~/.hermes to check whether the Ollama profile defines a kilocode provider and to review root kanban settings. The Ollama profile lacks kilocode, while the root kanban config is configured with auto-decomposition, dispatch timing, failure limits, and worker log rotation settings.

## Facts
- Ollama profile providers are ['apple-fm', 'llamacpp', 'macmlx', 'rapidmlx', 'turboquant']; kilocode is not present (None).
- Root config.yaml kanban settings: auto_decompose true; auto_decompose_per_tick 3; default_assignee ''; dispatch_in_gateway true; dispatch_interval_seconds 60; dispatch_stale_timeout_seconds 14400; failure_limit 1; orchestrator_profile ''; worker_log_backup_count 1; worker_log_rotate_bytes 2097152; max_in_progress 1.
- known_builtin_toolsets lists cli with browser.

## Concepts
- Ollama provider configuration
- kanban orchestration
- YAML configuration

## Files
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
