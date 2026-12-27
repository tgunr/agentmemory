---
type: Search
title: Locate freshGatewayWsUrl definition and IPC usage
description: grep in desktop electron-main bundle
resource: agentmemory://observation/obs_mt3do5dq_4ccafb1f9ee2
tags: ["gateway WebSocket URL", "Electron IPC", "search"]
timestamp: 2026-08-21T20:04:18.107774+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Searched the built desktop electron-main bundle to find where freshGatewayWsUrl is defined and how it is invoked through the IPC wrapper. The function is defined as an async profile-scoped helper and is exposed via gatewayWsUrlIpcResult.

## Facts
- Function defined at line 22984: async function freshGatewayWsUrl(profile)
- Called at line 26011 via gatewayWsUrlIpcResult(() => freshGatewayWsUrl(profile))
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs

## Concepts
- gateway WebSocket URL
- Electron IPC

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`

_Importance: 2 · Confidence: 1_
