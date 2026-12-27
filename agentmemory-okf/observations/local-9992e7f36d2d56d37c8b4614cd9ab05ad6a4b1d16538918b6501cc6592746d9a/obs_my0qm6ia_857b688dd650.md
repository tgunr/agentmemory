---
type: CommandRun
title: Connector status check via manage_connections
description: Cron task queried all integration connectors; none connected
resource: agentmemory://observation/obs_my0qm6ia_857b688dd650
tags: ["integration connector status", "OAuth token expiry", "cron health check", "commandrun"]
timestamp: 2026-12-23T23:01:54.418087+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 4
confidence: 1
---
# Summary

A scheduled cron task polled the status of all managed integration connectors. Every connector is enabled but disconnected; gmail and googlecalendar have expired OAuth accounts that are inactive, while the rest have no accounts configured at all. No integrations are currently usable.

## Facts
- Tool manage_connections called with action=status by cron task 579965e2d62f
- 23+ connectors reported, all enabled=true but connected=false
- gmail: 1 account gmail_burion-jarry status expired, inactive
- googlecalendar: 2 accounts (googlecalendar_kele-quar, googlecalendar_poney-songy) both expired, inactive
- All other connectors (notion, googlesheets, slack, supabase, googledrive, googledocs, linear, airtable, jira, googletasks, asana, peopledatalabs, discordbot, calendly, apollo, semrush, confluence, sendgrid, box, etc.) have no accounts
- connectionStatus and statusReason are null for every connector

## Concepts
- integration connector status
- OAuth token expiry
- cron health check

_Importance: 4 · Confidence: 1_
