---
type: CommandRun
title: Filesystem search for download_playlist* timed out
description: Full filesystem find command exceeded 120s timeout
resource: agentmemory://observation/obs_mxz0snw7_a686ec62391c
tags: ["filesystem search", "command timeout", "commandrun"]
timestamp: 2026-12-22T18:11:20.695135+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

A broad filesystem search for files matching "download_playlist*" timed out after 120 seconds without returning results. The search path was too wide; scoping to specific directories would avoid the timeout.

## Facts
- Command: find / -name 'download_playlist*' -not -path '*/proc/*' 2>/dev/null | head -20
- Timeout set to 120 seconds, exit code 124
- Search traversed entire filesystem (/) excluding /proc
- No results returned before timeout

## Concepts
- filesystem search
- command timeout

_Importance: 2 · Confidence: 1_
