---
type: discovery
title: Discovered port announcement mechanism via readyFile in electron-main.mjs
description: grep revealed readDashboardReadyFile/waitForDashboardReadyFile and child.stdout handlers
resource: agentmemory://observation/obs_mt3dsg78_e1b988d1541d
tags: ["port discovery", "ready file", "Electron main process", "child process stdout", "Hermes backend", "discovery"]
timestamp: 2026-08-21T20:07:38.746715+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

The grep search discovered that the Hermes Electron main process discovers the backend port through two mechanisms: reading a JSON ready file (readDashboardReadyFile/waitForDashboardReadyFile triggered by options.readyFile) and listening to child process stdout. The ready file path parses the port from a JSON file, while stdout handlers provide an alternative port announcement path with timeout error handling.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs
- Line 1610: readDashboardReadyFile parses JSON from readyFile to extract port
- Line 1622: waitForDashboardReadyFile waits for ready file with child process and timeout
- Line 1639: port extracted via readDashboardReadyFile(readyFile)
- Line 1668-1669: waitForDashboardReadyFile invoked when options.readyFile is set
- Lines 1575-1605: child stdout data listeners with port announcement timeout errors
- Lines 2092-2169 and 14187: additional child stdout setEncoding and data handlers

## Concepts
- port discovery
- ready file
- Electron main process
- child process stdout
- Hermes backend

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 4 · Confidence: 1_
