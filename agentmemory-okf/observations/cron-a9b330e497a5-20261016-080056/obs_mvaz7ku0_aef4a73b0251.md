---
type: discovery
title: Check connector connection status
description: Querying the status of available external integrations
resource: agentmemory://observation/obs_mvaz7ku0_aef4a73b0251
tags: ["external connector management", "MCP (Model Context Protocol)", "integration status", "discovery"]
timestamp: 2026-10-16T13:01:04.438774+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261016_080056
importance: 3
confidence: 1
---
# Summary

The system queried the current status of all managed external service connectors. It revealed that while many integrations are enabled, none have established active connections.

## Facts
- All listed connectors are currently enabled but not connected.
- Supported connectors include Notion, Slack, Supabase, HubSpot, Linear, Airtable, Jira, Asana, and various MCP-specific integrations (e.g., ahrefs_mcp, cloudflare_mcp).
- Connection status for all retrieved connectors is null.

## Concepts
- external connector management
- MCP (Model Context Protocol)
- integration status

_Importance: 3 · Confidence: 1_
