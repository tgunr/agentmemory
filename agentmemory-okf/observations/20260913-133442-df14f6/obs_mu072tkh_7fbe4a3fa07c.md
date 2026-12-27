---
type: CommandRun
title: macOS Messages database found at standard location
description: Terminal command confirmed chat.db exists in ~/Library/Messages
resource: agentmemory://observation/obs_mu072tkh_7fbe4a3fa07c
tags: ["macOS Messages database", "chat.db", "terminal command execution", "commandrun"]
timestamp: 2026-09-13T19:16:09.131802+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify the existence of the macOS Messages database at ~/Library/Messages/chat.db. The command succeeded with exit code 0, confirming the database exists and is readable, with a file size of approximately 23 MB.

## Facts
- Command: ls -la ~/Library/Messages/chat.db 2>/dev/null && echo "Database found" || echo "Database not found or locked"
- Database path: /Users/davec/Library/Messages/chat.db
- File size: 24109056 bytes (~23 MB)
- Permissions: -rw-r--r--@
- Owner: davec staff
- Exit code: 0

## Concepts
- macOS Messages database
- chat.db
- terminal command execution

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 3 · Confidence: 1_
