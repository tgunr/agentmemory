---
type: CommandRun
title: Merged mcp_servers and kanban into worker config
description: Ran Python YAML merge script in ~/.hermes
resource: agentmemory://observation/obs_muqo1ie1_78aa2cc80125
tags: ["YAML config merge", "mcp_servers", "kanban configuration", "commandrun"]
timestamp: 2026-10-02T07:53:02.039160+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A Python script read the mcp_servers block from profiles/cc/config.yaml, stripped any existing kanban/mcp_servers blocks from profiles/worker/config.yaml, inserted both blocks before _config_version, and validated the result with yaml.safe_load. The worker config now contains 24 mcp servers and a kanban section with worker as default assignee.

## Facts
- Source: profiles/cc/config.yaml; Destination: profiles/worker/config.yaml
- Extracted mcp_servers block from source: 160 lines, 24 servers
- Inserted kanban block: dispatch_in_gateway true, interval 60s, failure_limit 3, max_in_progress 1, auto_decompose true, auto_decompose_per_tick 3, default_assignee worker
- Stripped existing kanban and mcp_servers blocks from destination before inserting both before _config_version
- YAML parsed successfully; keys: _config_version, kanban, mcp_servers, model, providers
- model: kilo-auto/efficient, provider: kilocode; exit code 0

## Concepts
- YAML config merge
- mcp_servers
- kanban configuration

## Files
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
