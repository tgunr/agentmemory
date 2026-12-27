---
type: CommandRun
title: manage_connections status check reveals expired OAuth accounts
description: Cron task c8a... queried all connector statuses; most are enabled but disconnected
resource: agentmemory://observation/obs_my325ajc_d99dda66d496
tags: ["connector management", "OAuth connection status", "expired credentials", "gestión de conectores", "commandrun"]
timestamp: 2026-12-25T14:00:14.232251+00:00
source: agentmemory
session_id: local-6e744b271a4508b3b007d16c1af6cd4a9fe5510407117d557a169daf2cdfd8af
importance: 4
confidence: 1
---
# Summary

A scheduled connection status check returned the state of all configured connectors. Gmail and GoogleCalendar have expired OAuth accounts requiring re-authentication, while the remaining connectors have no linked accounts. This indicates several integrations are not currently usable until credentials are refreshed.

## Facts
- Tool: manage_connections with action "status"; duration 4178ms; status ok; no error
- Task ID: cron:a9b330e497a5:d7b8043fc9524f8f8dd16f317e5c23a6
- Gmail connector has account "gmail_burion-jarry" with status "expired", active: false
- GoogleCalendar connector has two expired accounts: "googlecalendar_kele-quar" and "googlecalendar_stylet-banak"
- All listed connectors are enabled: true but connected: false with null connectionStatus
- Other connectors with no accounts: notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira, googletasks, asana, peopledatalabs, discordbot, calendly, apollo, semrush, confluence, sendgrid, box (output truncated)

## Concepts
- connector management
- OAuth connection status
- expired credentials
- gestión de conectores

## Files
- `manage_connections`

_Importance: 4 · Confidence: 1_
