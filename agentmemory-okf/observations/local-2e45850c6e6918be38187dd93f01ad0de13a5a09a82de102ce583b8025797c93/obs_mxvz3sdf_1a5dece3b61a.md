---
type: CommandRun
title: Himalaya email search returns empty for both accounts
description: Searched default and Gmail accounts for emails after 2026-12-20
resource: agentmemory://observation/obs_mxvz3sdf_1a5dece3b61a
tags: ["himalaya CLI", "email envelope search", "IMAP search", "commandrun"]
timestamp: 2026-12-20T15:00:41.955620+00:00
source: agentmemory
session_id: local-2e45850c6e6918be38187dd93f01ad0de13a5a09a82de102ce583b8025797c93
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search two email accounts for messages after 2026-12-20. Both the default and Gmail accounts returned empty result sets with exit code 0, indicating no matching emails were found. The operation completed successfully in approximately 1.5 seconds.

## Facts
- Ran himalaya envelope search for "after 2026-12-20" on accounts default and gmail
- Both result tables were empty; no matching emails found
- Exit code 0, status ok, duration 1498 ms
- tool_call_id: call_2eeb58b1741847bef678172d

## Concepts
- himalaya CLI
- email envelope search
- IMAP search

_Importance: 2 · Confidence: 1_
