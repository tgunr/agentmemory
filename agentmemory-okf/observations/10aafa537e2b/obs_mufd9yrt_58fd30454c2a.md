---
type: Error
title: File not found: entry.tsx in ui-tui app
description: Attempted to read entry point file that does not exist
resource: agentmemory://observation/obs_mufd9yrt_58fd30454c2a
tags: ["file not found", "ui-tui", "entry point", "error"]
timestamp: 2026-09-24T10:06:12.690664+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

An attempt to read the entry.tsx file under the ui-tui app directory failed because the file does not exist at that path. This indicates the expected entry point may be located elsewhere or not yet created.

## Facts
- Path attempted: /Users/davec/.hermes/hermes-agent/ui-tui/src/app/entry.tsx
- Result: File not found (total_lines=0, file_size=0, is_binary=false)
- No content returned; read_file failed with error

## Concepts
- file not found
- ui-tui
- entry point

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/src/app/entry.tsx`

_Importance: 2 · Confidence: 1_
