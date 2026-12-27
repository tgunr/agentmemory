---
type: file_edit
title: Removed sandbox violation documentation from API.md
description: Deleted HTTP 403 sandbox violation section and web mode sandbox check note
resource: agentmemory://observation/obs_mupv7e5g_8dd73c7690cd
tags: ["API documentation", "HTTP error codes", "sandbox violation", "file_edit"]
timestamp: 2026-10-01T18:25:47.616560+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 5
confidence: 1
---
# Summary

The API documentation was edited to remove all references to sandbox violations and HTTP 403 responses, including removing the 403 error code listing, its JSON example, and the note that input and output_dir are sandbox-checked in web mode. This suggests sandbox enforcement may have been removed or is being documented elsewhere.

## Facts
- Removed "- `403` — Sandbox violation" bullet from error codes list
- Removed sandbox violation JSON example block with "Access denied: path outside sandbox"
- Removed "- both `input` and `output_dir` are sandbox-checked in web mode" validation behavior note
- Patch applied successfully to /Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md

## Concepts
- API documentation
- HTTP error codes
- sandbox violation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/API.md`

_Importance: 5 · Confidence: 1_
