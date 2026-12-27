---
type: CommandRun
title: manage_connections status check shows all connectors enabled but unconnected
description: Tool call call_31c62ea21baa4ebc87f04efe8a911c3b completed in 8429ms
resource: agentmemory://observation/obs_mxxce0gy_48ef0533a4ad
tags: ["connector management", "hosted connections status", "OAuth connector provisioning", "commandrun"]
timestamp: 2026-12-21T14:00:20.194986+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 3
confidence: 1
---
# Summary

A hosted connector status check was executed via manage_connections. Every connector is enabled but none are connected, meaning no OAuth accounts are linked to any service. The operation succeeded without errors in 8.4 seconds.

## Facts
- Tool: manage_connections with action=status, kind=hosted
- Status: ok, no error, duration 8429ms
- Task ID: cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67
- 23+ connectors listed including gmail, googlecalendar, notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira, asana, shopify, discordbot, calendly, apollo, semrush, confluence, sendgrid, box
- All connectors have enabled=true and connected=false with null connectionStatus and empty accounts
- Output was truncated after listing approximately 22 connectors

## Concepts
- connector management
- hosted connections status
- OAuth connector provisioning

_Importance: 3 · Confidence: 1_
