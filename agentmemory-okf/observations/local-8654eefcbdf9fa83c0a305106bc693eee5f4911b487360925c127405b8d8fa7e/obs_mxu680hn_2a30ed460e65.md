---
type: CommandRun
title: Grep for viewer host/port in agentmemory bundle
description: No matches returned for VIEWER_HOST or viewerPort listen patterns
resource: agentmemory://observation/obs_mxu680hn_2a30ed460e65
tags: ["grep", "agentmemory viewer", "host binding", "commandrun"]
timestamp: 2026-12-19T08:44:24.059488+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 2
confidence: 1
---
# Summary

A grep inspection of the agentmemory distribution bundle did not find VIEWER_HOST or viewerPort listen/host references. This suggests the viewer binding may use different variable or option names, or may not be configured in that bundle.

## Facts
- Command searched /opt/mcp/agentmemory/dist/index.mjs for VIEWER_HOST with 200 characters of surrounding context
- Command also searched the same file for viewerPort with listen or host context
- Exit code was 0 and output contained no matching lines

## Concepts
- grep
- agentmemory viewer
- host binding

## Files
- `/opt/mcp/agentmemory/dist/index.mjs`

_Importance: 2 · Confidence: 1_
