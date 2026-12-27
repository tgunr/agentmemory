---
type: discovery
title: Hosted connector status: all enabled, none connected, Gmail and Calendar accounts expired
description: manage_connections status check for hosted integrations
resource: agentmemory://observation/obs_my1mq3pa_0db26d0f6bfe
tags: ["hosted connector status", "OAuth account expiry", "Gmail integration", "Google Calendar integration", "connection reauthorization", "discovery"]
timestamp: 2026-12-24T14:00:45.118516+00:00
source: agentmemory
session_id: local-16ea23640c01124a7a3cf931bd2a84000df3b5864cda064a19da20bba6e73aeb
importance: 5
confidence: 1
---
# Summary

A status check of hosted integrations showed every connector is enabled but none are currently connected. Gmail and Google Calendar accounts are present but expired, meaning authenticated operations against those services will fail until re-authorization. The truncated output leaves some later connector details unconfirmed.

## Facts
- manage_connections was called with action=status and kind=hosted; it completed successfully in 2770ms with no errors
- All listed connectors have enabled=true but connected=false, including gmail, googlecalendar, notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira, googletasks, asana, peopledatalabs, discordbot, calendly, apollo, semrush, confluence, sendgrid, and box
- gmail account with label gmail_burion-jarry has status expired and active=false
- googlecalendar has two accounts, googlecalendar_kele-quar and googlecalendar_poney-songy, both with status expired and active=false
- notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira and most other connectors have empty accounts arrays
- Tool output was truncated mid-way through the box connector entry, so the full connector list is not fully visible

## Concepts
- hosted connector status
- OAuth account expiry
- Gmail integration
- Google Calendar integration
- connection reauthorization

_Importance: 5 · Confidence: 1_
