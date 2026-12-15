---
type: FileRead
title: Read app.py orchestrator
description: Exploring the main entry point of ImgTagPlus
resource: agentmemory://observation/obs_muqnq1ww_9fc917a31717
tags: ["orchestrator pattern", "metadata sidecar", "human-in-the-loop feedback", "tag reconciliation", "fileread"]
timestamp: 2026-10-02T07:44:07.466607+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

The file was read to understand the high-level workflow of the application. It reveals an architecture centered around a scanning process that reconciles automated machine-generated tags with human-verified feedback stored in sidecar files.

## Facts
- app.py serves as the main orchestrator, tying together scanning, tagging, metadata writing, and monitoring.
- The module includes a function `_refresh_scan_feedback` designed to honor persisted human feedback during rescans.
- It uses sidecar files to manage user-confirmed tags and overrides to prevent machine guesses from clobbering human input.
- Key imports include `imgtagplus.scanner`, `imgtagplus.metadata`, `imgtagplus.tags`, and `imgtagplus.monitor`.

## Concepts
- orchestrator pattern
- metadata sidecar
- human-in-the-loop feedback
- tag reconciliation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
