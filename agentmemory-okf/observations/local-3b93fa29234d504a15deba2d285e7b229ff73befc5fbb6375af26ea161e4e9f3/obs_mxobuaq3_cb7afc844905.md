---
type: CommandRun
title: Search emails via himalaya CLI
description: Attempting to list recent envelopes in INBOX
resource: agentmemory://observation/obs_mxobuaq3_cb7afc844905
tags: ["CLI timeout", "email envelope search", "himalaya", "commandrun"]
timestamp: 2026-12-15T06:35:04.779158+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The attempt to search for email envelopes using the himalaya CLI timed out after 60 seconds. As a result, no JSON data was captured, and the command returned exit code 124.

## Facts
- Command used: himalaya envelope search --account default --mailbox INBOX
- The command failed with EXIT:124, indicating a timeout occurred.
- The output file /tmp/him-default.json is empty (0 bytes).
- The search was filtered for messages after 2026-12-13.

## Concepts
- CLI timeout
- email envelope search
- himalaya

## Files
- `/tmp/him-default.json`
- `/tmp/him-default.err`

_Importance: 3 · Confidence: 1_
