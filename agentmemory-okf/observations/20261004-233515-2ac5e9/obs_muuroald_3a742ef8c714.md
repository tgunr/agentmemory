---
type: CommandRun
title: Observer plugin and kanban profile activity verified
description: Terminal command checked plugin presence and queried last 7 days of session data
resource: agentmemory://observation/obs_muuroald_3a742ef8c714
tags: ["agentmemory_observer plugin", "Hermes profiles", "SQLite session tracking", "kanban worker profiles", "commandrun"]
timestamp: 2026-10-05T04:45:48.573567+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 5
confidence: 1
---
# Summary

A terminal command verified the agentmemory_observer plugin is installed at the top level and in most Hermes profiles (ai, cc, default, ollama, systems), but missing from designer and worker. It also queried ~/.hermes/state.db for session activity over the last 7 days, showing kanban source had 46 sessions with 516 tool calls in the default profile, indicating active kanban worker usage.

## Facts
- agentmemory_observer plugin exists at /Users/davec/.hermes/plugins/agentmemory_observer (top-level: YES)
- Plugin present in profiles: ai, cc, default, ollama, systems
- Plugin missing from profiles: designer, worker
- Kanban source: 46 sessions, 516 tool calls in default profile (last 7 days)
- Desktop source: 50 sessions, 1758 tool calls in default profile (last 7 days)
- Cron source: 59 sessions, 218 tool calls in default profile (last 7 days)
- Command was flagged by security scan for nested executable body but auto-approved

## Concepts
- agentmemory_observer plugin
- Hermes profiles
- SQLite session tracking
- kanban worker profiles

## Files
- `/Users/davec/.hermes/plugins/agentmemory_observer`
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
