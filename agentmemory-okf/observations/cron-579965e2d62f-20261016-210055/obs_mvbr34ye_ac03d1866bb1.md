---
type: discovery
title: Check connector connection status
description: Querying the current status of all managed integrations
resource: agentmemory://observation/obs_mvbr34ye_ac03d1866bb1
tags: ["connector management", "MCP connectors", "integration status", "discovery"]
timestamp: 2026-10-17T02:01:26.483680+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261016_210055
importance: 3
confidence: 1
---
# Summary

The user requested the status of all managed connections. The response reveals that while all integrations are enabled in the system, none are currently authenticated or connected.

## Facts
- All listed connectors (Notion, Slack, Supabase, HubSpot, Linear, etc.) are currently enabled.
- All connectors are currently disconnected (connected: false).
- The system supports a wide variety of MCP connectors including Adobe Marketing, Ahrefs, Amplitude, and Cloudflare.

## Concepts
- connector management
- MCP connectors
- integration status

_Importance: 3 · Confidence: 1_
