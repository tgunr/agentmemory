---
type: CommandRun
title: Inspected Hermes Desktop log for shutdown errors
description: Read lines 420-570 of ~/.hermes/logs/desktop.log; shows graceful-shutdown API errors
resource: agentmemory://observation/obs_mxm9kmed_c3b407223fd2
tags: ["Hermes Desktop logging", "Electron shutdown / graceful quit", "API request lifecycle errors", "app.asar packaged app", "commandrun"]
timestamp: 2026-12-13T19:56:01.765366+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 2
confidence: 1
---
# Summary

A terminal command read a chunk of the Hermes Desktop log and captured stack traces from API calls that failed with "Hermes Desktop is quitting." during shutdown. This is expected behavior when the app quits mid-request, but the log should be checked if the shutdown itself is premature or causing user-visible issues.

## Facts
- Command was `sed -n '420,570p' ~/.hermes/logs/desktop.log` with 92ms duration and no error.
- Log lines from 2026-12-13 12:37:39,438 show repeated "Hermes Desktop is quitting." errors on API requests GET /api/tools/toolsets and POST /api/sessions/owner-backfill.
- Stack traces reference the packaged desktop app at Hermes.app/Contents/Resources/app.asar/dist/electron-chunk-main-Z46QU6LC.mjs, with shutdown via Object.run [as shutdown].
- Errors appear to occur during app shutdown/quit rather than a failure condition; tool status was "ok".

## Concepts
- Hermes Desktop logging
- Electron shutdown / graceful quit
- API request lifecycle errors
- app.asar packaged app

## Files
- `~/.hermes/logs/desktop.log`

_Importance: 2 · Confidence: 1_
