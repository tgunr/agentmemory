---
type: CommandRun
title: manage_connections status check returned all connectors disabled
description: Hosted connector inventory shows enabled but unconnected state
resource: agentmemory://observation/obs_mxzb5fdl_4be62e3e8f6b
tags: ["connector management", "hosted SaaS integrations", "connection status", "commandrun"]
timestamp: 2026-12-22T23:01:12.345365+00:00
source: agentmemory
session_id: local-d0cb2127e55a5f9f17fd4bd896bdb713218afbe232ea424ce7101bdf0d0a3602
importance: 4
confidence: 1
---
# Summary

The manage_connections tool was called to list hosted connector statuses. Every connector is enabled but none are connected, have accounts, or disabled tools, indicating an integration environment where connectors are available but not yet authenticated or linked.

## Facts
- Tool: manage_connections, action=status, kind=hosted
- Duration: 2966ms, status=ok, no error
- Task ID: cron:579965e2d62f:800dc57d8c414c048a993a42e1ae00e0
- All returned connectors have enabled=true, connected=false, connectionStatus=null, disabledTools=[], accounts=[]
- Visible connectors include gmail, googlecalendar, notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira, googletasks, asana, peopledatalabs, shopify, discordbot, calendly, apollo, semrush, confluence, sendgrid, box, ashby
- Output was truncated after the ashby connector entry

## Concepts
- connector management
- hosted SaaS integrations
- connection status

_Importance: 4 · Confidence: 1_
