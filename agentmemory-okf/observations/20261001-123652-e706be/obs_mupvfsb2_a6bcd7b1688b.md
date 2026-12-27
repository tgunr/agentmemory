---
type: file_edit
title: SPEC.md updated to remove sandbox restrictions
description: web UI browsing behavior documentation change
resource: agentmemory://observation/obs_mupvfsb2_a6bcd7b1688b
tags: ["security model", "sandbox restrictions", "web UI", "file system access", "file_edit"]
timestamp: 2026-10-01T18:32:19.211442+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

The SPEC.md documentation was edited to change the documented web UI browsing model from sandboxed-by-default with opt-in filesystem access to unrestricted browsing by default. Server-side browse and tag requests now accept any path the server process can read, reflecting a broader security posture in the documentation.

## Facts
- Patched /Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md at line 8
- Replaced: "The web UI defaults to sandboxed browsing unless full file system access is explicitly enabled."
- With: "The web UI browses without sandbox restrictions; server-side browse and tag requests accept any path the server process can read."
- Patch succeeded; lint skipped for .md files

## Concepts
- security model
- sandbox restrictions
- web UI
- file system access

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md`

_Importance: 4 · Confidence: 1_
