---
type: file_edit
title: Removed sandbox enforcement bullet from ARCHITECTURE.md
description: Documentation patch updated the architecture section for imgtagplus-fork
resource: agentmemory://observation/obs_mupva2tj_ad6689063ae7
tags: ["architecture documentation", "sandbox enforcement", "CLI and web pipeline", "file_edit"]
timestamp: 2026-10-01T18:27:52.900417+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 3
confidence: 1
---
# Summary

A patch removed a documentation bullet claiming sandbox enforcement lives in the server rather than the frontend. The rest of the architecture bullets remained intact, preserving the project's deployment and model recommendation guidance. This update likely reflects a correction or simplification of the documented architecture.

## Facts
- Deleted the line "- sandbox enforcement lives in the server, not in the frontend" from /Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md
- Retained bullets stating one shared pipeline for CLI and web requests keeps behavior aligned, local-only web serving avoids a separate API/auth layer, and model recommendations are advisory with unsupported models flagged by the UI
- Patch succeeded; linter was skipped because no linter exists for .md files

## Concepts
- architecture documentation
- sandbox enforcement
- CLI and web pipeline

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/docs/ARCHITECTURE.md`

_Importance: 3 · Confidence: 1_
