---
type: FileRead
title: Read Hermes backend lock file
description: post_tool_call hook captured reading backend.lock.json
resource: agentmemory://observation/obs_mtf80mcw_aa2f1b64410e
tags: ["Hermes backend lock file", "desktop-ssh session metadata", "process runtime state", "fileread"]
timestamp: 2026-08-30T02:59:16.397996+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 2
confidence: 1
---
# Summary

The agent read a Hermes backend lock file that records an active desktop-ssh session. The file contains runtime metadata including process ID, port, profile, Hermes installation paths, token fingerprint, and timestamps, indicating an active AI backend process is running.

## Facts
- File path: /Users/davec/.hermes/desktop-ssh/0321b41612da1754079cf164919b8e36/backend.lock.json
- Ownership ID: 0321b41612da1754079cf164919b8e36
- PID: 62582, port: 54208, profile: ai
- Hermes path: /Users/davec/.pyenv/shims/hermes, Hermes home: /Users/davec/.hermes
- Token fingerprint: 3f4569640d88a89c40ac9cab9c47bea8
- Protocol version: 1, schema version: 2, started at: 2026-08-30T02:39:10.441Z

## Concepts
- Hermes backend lock file
- desktop-ssh session metadata
- process runtime state

## Files
- `/Users/davec/.hermes/desktop-ssh/0321b41612da1754079cf164919b8e36/backend.lock.json`

_Importance: 2 · Confidence: 1_
