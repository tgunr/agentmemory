---
type: CommandRun
title: Explore macOS Mail directory structure
description: Locating Mail V10 containers and INBOX.mbox paths
resource: agentmemory://observation/obs_mxnn1jr5_219fa561143b
tags: ["macOS Mail storage", "mbox format", "Library Mail directory", "commandrun"]
timestamp: 2026-12-14T19:00:52.673367+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 2
confidence: 1
---
# Summary

The user ran directory listing commands to map the macOS Mail storage hierarchy. This identifies the specific UUID-named folders containing the INBOX.mbox files for further inspection.

## Facts
- Mail data is located in ~/Library/Mail/V10/
- INBOX.mbox directories follow a UUID-based structure within V10
- Example path: /Users/davec/Library/Mail/V10/5C7C2487-79E5-4187-8B9E-45F2474ACD4A/INBOX.mbox/

## Concepts
- macOS Mail storage
- mbox format
- Library Mail directory

## Files
- `~/Library/Mail/V10/`

_Importance: 2 · Confidence: 1_
