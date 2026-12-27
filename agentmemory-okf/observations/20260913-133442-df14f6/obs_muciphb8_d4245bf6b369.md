---
type: CommandRun
title: Find command denied access to Documents directory
description: Terminal search for Eviction directories failed with Operation not permitted
resource: agentmemory://observation/obs_muciphb8_d4245bf6b369
tags: ["file system search", "permission denied", "find command", "commandrun"]
timestamp: 2026-09-22T10:14:56.226487+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

A terminal find command was run to locate directories named "Eviction" under /Users/davec/Documents with a maximum depth of 2. The operation was denied permission to access /Users/davec/Documents, producing an "Operation not permitted" error despite an exit code of 0. This indicates a filesystem permission restriction blocking the search.

## Facts
- Executed: find /Users/davec/Documents -maxdepth 2 -name "Eviction" -type d 2>&1
- Error: find: /Users/davec/Documents: Operation not permitted
- Exit code: 0
- Searched for directories named Eviction within max depth 2

## Concepts
- file system search
- permission denied
- find command

## Files
- `/Users/davec/Documents`

_Importance: 2 · Confidence: 1_
