---
type: CommandRun
title: Dashboard ready file mechanism found in electron-main.mjs
description: grep for makeDashboardReadyFile and related functions in dist/electron-main.mjs
resource: agentmemory://observation/obs_mt3du9bg_a38d5eef65c3
tags: ["IPC handshake via ready file", "Electron main process", "HERMES_DESKTOP_READY_FILE", "commandrun"]
timestamp: 2026-08-21T20:09:03.143898+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A grep command searched electron-main.mjs for dashboard ready file related code. It found makeDashboardReadyFile() which creates a temporary file containing a port number, readDashboardReadyFile() which reads that port, and waitForDashboardReadyFile() which waits for it. The ready file is passed to child processes via HERMES_DESKTOP_READY_FILE environment variable and deleted after the port announcement is received. This appears to be an IPC handshake mechanism between Electron main and the dashboard backend.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- makeDashboardReadyFile() defined at line 19715
- readDashboardReadyFile(readyFile) defined at line 1610, parses JSON from file to get port
- waitForDashboardReadyFile(readyFile, child, timeoutMs) defined at line 1622
- HERMES_DESKTOP_READY_FILE env var set at lines 24731 and 24981
- Ready file cleaned up with fs24.unlink at line 24765
- Used at lines 24699 and 24947 when backend.readyFile is true

## Concepts
- IPC handshake via ready file
- Electron main process
- HERMES_DESKTOP_READY_FILE

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 5 · Confidence: 1_
