---
type: FileRead
title: Inspect resolveViewerHost in agentmemory compiled bundle
description: Read /opt/mcp/agentmemory/dist/index.mjs around viewer host handling
resource: agentmemory://observation/obs_mxu69ww8_7aaba0a7e5be
tags: ["viewer host resolution", "loopback host handling", "allowed hosts", "fileread"]
timestamp: 2026-12-19T08:45:52.712425+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 2
confidence: 1
---
# Summary

A terminal command read a short section of the compiled agentmemory bundle to inspect viewer host resolution and allowed-host construction. The code shows loopback-aware default host behavior and override support for allowed hosts.

## Facts
- resolveViewerHost returns process.env.AGENTMEMORY_VIEWER_HOST trimmed, defaulting to 127.0.0.1.
- isLoopbackHost treats 127.0.0.1, ::1, and localhost as loopback.
- buildAllowedHosts adds parsed origin hosts when bindHost is loopback, plus localhost, 127.0.0.1, and [::1] entries with the listen port.
- buildAllowedHosts also includes hosts from readAllowedHostsOverride().

## Concepts
- viewer host resolution
- loopback host handling
- allowed hosts

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`

_Importance: 2 · Confidence: 1_
