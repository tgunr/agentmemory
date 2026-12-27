---
type: CommandRun
title: manage_connections status check returned all connectors enabled but none connected
description: Post-tool-call hook output for tool_call_id call_1c51d22850c54bf99cbe2f89e59fcebd
resource: agentmemory://observation/obs_mxyruuqo_f36b2ea9469e
tags: ["manage_connections", "hosted connectors", "OAuth connector status", "commandrun"]
timestamp: 2026-12-22T14:01:06.336665+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

A status check was run against hosted connections via manage_connections. The result confirms that over 20 third-party connectors are all enabled in the system, but none are currently connected—no accounts are linked and no tools are disabled—indicating an integration environment that is configured but not yet authenticated.

## Facts
- Tool: manage_connections with action "status" and kind "hosted"
- Duration: 2241ms, status: ok, no error
- Task ID: cron:a9b330e497a5:4ae629df52b5422490ae4cb89ddef314
- 22 connectors listed (gmail, googlecalendar, notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira, googletasks, asana, peopledatalabs, shopify, discordbot, calendly, apollo, semrush, confluence, sendgrid, box, plus more truncated)
- All connectors have enabled: true but connected: false
- All connectors show connectionStatus: null, statusReason: null, empty accounts[], empty disabledTools[]

## Concepts
- manage_connections
- hosted connectors
- OAuth connector status

_Importance: 5 · Confidence: 1_
