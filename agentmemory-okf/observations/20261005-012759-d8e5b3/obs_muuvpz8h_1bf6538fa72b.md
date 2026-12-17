---
type: discovery
title: Sample user prompts from local state database
description: Querying sqlite3 ~/.hermes/state.db for historical user interactions
resource: agentmemory://observation/obs_muuvpz8h_1bf6538fa72b
tags: ["user intent analysis", "SQLite query", "MCP servers", "session history", "discovery"]
timestamp: 2026-10-05T06:39:05.631412+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The agent executed a SQL query against the local Hermes state database to sample recent user prompts. This provides insight into the diverse range of tasks users perform, which helps in understanding the expected capabilities and context requirements of the system.

## Facts
- Queried messages from the last 30 days from 'desktop' and 'tui' sources.
- Extracted 45 random user prompts to understand typical user behavior and task variety.
- Prompt types include: legal/eviction advice, coding/configuration (VS Code, JSON, DXF), technical troubleshooting (imessage-exporter, MCP servers, browser tools), and feature requests (usage meter).
- Models involved in recent sessions: kilo-auto (free, efficient, balanced), stepfun/step-3.7-flash, upstage/solar-pro4, and Qwen3.5.

## Concepts
- user intent analysis
- SQLite query
- MCP servers
- session history

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
