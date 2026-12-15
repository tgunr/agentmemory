---
type: Error
title: Code execution timeout
description: Search for Telegram bot tokens in ~/.hermes failed
resource: agentmemory://observation/obs_mxni4f6o_56852b5f8a15
tags: ["regex pattern matching", "file system traversal", "credential scanning", "kernel timeout", "Telegram bot token", "error"]
timestamp: 2026-12-14T16:43:08.640811+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

An attempt to scan the ~/.hermes directory for sensitive Telegram bot tokens via a Python script failed because the process exceeded the 300s execution limit. This suggests the file system traversal or file reading is too intensive for the current environment constraints.

## Facts
- The execution timed out after 300 seconds.
- The kernel was killed and its state was lost due to the timeout.
- The script attempted to scan ~/.hermes for Telegram bot tokens using regex: [0-9]{8,10}:AA[A-Za-z0-9_-]{30,}
- The script implementation attempted to skip large directories like 'models' and 'node_modules' and files over 200MB.

## Concepts
- regex pattern matching
- file system traversal
- credential scanning
- kernel timeout
- Telegram bot token

## Files
- `~/.hermes`

_Importance: 4 · Confidence: 1_
