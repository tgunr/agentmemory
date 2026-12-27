---
type: FileRead
title: Read Hermes desktop backend spawn logic
description: electron-main.mjs lines 24700-24780
resource: agentmemory://observation/obs_mt3dt8g2_13e3bb83cda3
tags: ["Electron main process", "Hermes backend startup", "child process spawn", "WebSocket authentication", "fileread"]
timestamp: 2026-08-21T20:08:15.359008+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read a section of the Electron main bundle showing how a Hermes desktop backend child process is spawned, environment-pinned, tracked in a pool, and brought to readiness before a dashboard auth token is adopted and a WebSocket probe is performed. This is core desktop backend lifecycle code.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs (27877 lines, 919331 bytes)
- Read offset 24700, limit 80, output truncated
- Code calls assertLocalProfileCanStart before spawning backend
- Backend spawned via spawn6 with hiddenWindowsChildOptions, cwd=hermesCwd
- Env vars set: HERMES_HOME, TERMINAL_CWD, HERMES_DASHBOARD_SESSION_TOKEN, HERMES_DESKTOP="1", HERMES_WEB_DIST, optional HERMES_DESKTOP_READY_FILE
- Child tracked via claimBackendChild and entry.process/entry.token
- Readiness gated by Promise.race([waitForDashboardPortAnnouncement, startFailed]) then waitForHermes
- Auth token adopted via adoptServedDashboardToken; WS URL built as ws://127.0.0.1:{port}/api/ws?token={authToken}

## Concepts
- Electron main process
- Hermes backend startup
- child process spawn
- WebSocket authentication

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 5 · Confidence: 1_
