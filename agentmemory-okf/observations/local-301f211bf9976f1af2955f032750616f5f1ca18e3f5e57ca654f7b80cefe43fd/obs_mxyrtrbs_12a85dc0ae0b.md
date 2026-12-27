---
type: CommandRun
title: manage_connections status check - all connectors enabled but disconnected
description: Post-tool-call hook output from a cron-scheduled connector status query
resource: agentmemory://observation/obs_mxyrtrbs_12a85dc0ae0b
tags: ["connection management", "hosted OAuth connectors", "managed connections", "commandrun"]
timestamp: 2026-12-22T14:00:15.256596+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 5
confidence: 1
---
# Summary

A scheduled cron task executed manage_connections with a status action and completed successfully in 2360ms. The response shows every configured connector is enabled but none are currently connected or authenticated, with no accounts linked and no disabled tools. This indicates a fresh or reset connector state requiring user OAuth flows before any integrations can be used.

## Facts
- Tool: manage_connections, action: status, kind: hosted
- Duration: 2360ms, status: ok, no error
- Task ID: cron:a9b330e497a5:4cf19a76c317435c8b99f6b4851fbc1c
- All listed connectors (gmail, googlecalendar, notion, slack, linear, supabase, jira, etc.) have enabled: true and connected: false
- connectionStatus, statusReason, disabledTools, and accounts fields are all null or empty for every connector

## Concepts
- connection management
- hosted OAuth connectors
- managed connections

## Files
- `manage_connections`

_Importance: 5 · Confidence: 1_
