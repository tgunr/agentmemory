---
type: CommandRun
title: List Himalaya envelopes and folders
description: Attempting to list email envelopes and folders via himalaya CLI
resource: agentmemory://observation/obs_mxnmqu9i_0551eb577949
tags: ["CLI", "himalaya email client", "email envelope", "commandrun"]
timestamp: 2026-12-14T18:52:33.078445+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes and folders using the himalaya CLI. While the envelope list succeeded, the folder list command failed because 'folder' is not a valid subcommand for this tool.

## Facts
- himalaya envelope list returned 3 recent messages (IDs: 368884, 368883, 368882)
- himalaya folder list failed with error: unrecognized subcommand 'folder'
- Robinhood, Houston Chronicle, and Military Star are recent senders

## Concepts
- CLI
- himalaya email client
- email envelope

_Importance: 2 · Confidence: 1_
