---
type: discovery
title: Check connection status of managed connectors
description: Invoked manage_connections with status action
resource: agentmemory://observation/obs_mxorrxpv_546a6aa5a531
tags: ["connector integration", "third-party authentication", "connection status", "discovery"]
timestamp: 2026-12-15T14:01:08.467585+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 3
confidence: 1
---
# Summary

The system queried the status of all available integration connectors. It revealed that while most connectors are enabled, none are currently authenticated or connected to active accounts.

## Facts
- Multiple connectors are enabled but currently not connected (connected: false)
- Connectors include: gmail, googlecalendar, notion, slack, supabase, googledrive, googledocs, linear, airtable, jira, googletasks, asana, peopledatalabs, shopify, discordbot, calendly, apollo, semrush, confluence, sendgrid, box, ashby, and adobe_marketing_agent
- All listed connectors have null connectionStatus and statusReason

## Concepts
- connector integration
- third-party authentication
- connection status

_Importance: 3 · Confidence: 1_
