---
type: CommandRun
title: SSH directory listing of Hermes session storage
description: Ran remote ls on pve.local to inspect .hermes sessions and pending_messages directories
resource: agentmemory://observation/obs_mu1k5pnt_a60dc8290bd7
tags: ["SSH remote command execution", "Hermes sessions", "pending_messages queue", "file system exploration", "commandrun"]
timestamp: 2026-09-14T18:10:05.217189+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 4
confidence: 1
---
# Summary

An SSH command was run against pve.local to inspect the Hermes application's local state directories. The sessions directory holds several large request_dump JSON files from late August and early September, while the pending_messages directory appears empty apart from a saved subfolder. This was read-only reconnaissance with no modifications made.

## Facts
- Executed SSH command against pve.local to list /home/davec/.hermes/sessions/ and /home/davec/.hermes/pending_messages/
- Sessions directory contains multiple request_dump JSON files dated Aug 28 through Sep 6, plus sessions.json (1664 bytes, Sep 14 12:37)
- Pending messages directory is essentially empty, containing only a "saved" subdirectory
- All listed files owned by davec:davec with 600 permissions; command exited with code 0

## Concepts
- SSH remote command execution
- Hermes sessions
- pending_messages queue
- file system exploration

## Files
- `/home/davec/.hermes/sessions/`
- `/home/davec/.hermes/pending_messages/`

_Importance: 4 · Confidence: 1_
