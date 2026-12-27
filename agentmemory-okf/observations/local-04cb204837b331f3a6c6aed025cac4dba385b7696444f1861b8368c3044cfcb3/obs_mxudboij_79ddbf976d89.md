---
type: Error
title: Write blocked: partial read overwrite protection
description: write_file refused to overwrite hermes-client.js due to paginated read
resource: agentmemory://observation/obs_mxudboij_79ddbf976d89
tags: ["file overwrite protection", "offset/limit pagination", "patch vs write_file", "error"]
timestamp: 2026-12-19T12:03:12.475051+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

A write_file attempt to overwrite hermes-client.js was rejected because the file had previously been read only partially via offset/limit pagination. The system requires reading every remaining page or switching to patch before overwriting, to avoid losing unrelated changes. The file remains unmodified.

## Facts
- Target path: /home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js
- File was last read with offset/limit pagination (partial view), blocking overwrite
- File was NOT modified; write was refused
- Must read all remaining pages with read_file, or use patch for edits
- Task ID: f52d0758-1a55-42b6-b0c8-c774d9f69415; Tool call ID: call_ebf57f37f7f9f40b589f3923
- Duration: 136ms

## Concepts
- file overwrite protection
- offset/limit pagination
- patch vs write_file

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/Hermes.popclipext/lib/hermes-client.js`

_Importance: 4 · Confidence: 1_
