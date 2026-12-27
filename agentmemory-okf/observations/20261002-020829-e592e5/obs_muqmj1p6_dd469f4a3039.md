---
type: CommandRun
title: Extracted identical kanban config blocks from 7 Hermes profiles
description: Searched ~/.hermes/profiles/{cc,designer,ollama,personal,ranch,shop,systems}/config.yaml
resource: agentmemory://observation/obs_muqmj1p6_dd469f4a3039
tags: ["kanban configuration", "Hermes profile config", "YAML worker dispatch settings", "commandrun"]
timestamp: 2026-10-02T07:10:40.984561+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

A terminal command grepped the kanban section from each profile's config.yaml under ~/.hermes/profiles/. Every profile returned the exact same kanban configuration, indicating a standardized worker dispatch setup across all Hermes profiles.

## Facts
- Command looped over 7 profiles: cc, designer, ollama, personal, ranch, shop, systems
- All 7 profiles have identical kanban YAML blocks
- kanban settings: dispatch_in_gateway=true, dispatch_interval_seconds=60, failure_limit=2, worker_log_rotate_bytes=2097152, worker_log_backup_count=1, orchestrator_profile='', default_assignee='', auto_decompose=true
- Command exit code was 0 with no errors

## Concepts
- kanban configuration
- Hermes profile config
- YAML worker dispatch settings

## Files
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/personal/config.yaml`
- `~/.hermes/profiles/ranch/config.yaml`
- `~/.hermes/profiles/shop/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 3 · Confidence: 1_
