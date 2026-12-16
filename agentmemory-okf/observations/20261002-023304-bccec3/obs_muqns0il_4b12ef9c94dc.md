---
type: FileRead
title: Read imgtagplus/app.py
description: Examining the main orchestrator logic
resource: agentmemory://observation/obs_muqns0il_4b12ef9c94dc
tags: ["orchestration pattern", "metadata sidecar", "human-in-the-loop feedback", "tagging taxonomy", "fileread"]
timestamp: 2026-10-02T07:45:38.970204+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

The user read the main entry point of the application to understand the orchestration flow and how human feedback is processed during scans. This provides context on how the system manages the lifecycle of image tags and sidecar metadata.

## Facts
- app.py serves as the main orchestrator for ImgTagPlus, tying together scanning, tagging, metadata writing, and monitoring.
- The core logic includes a `_refresh_scan_feedback` function designed to honor persisted human feedback from sidecar files.
- The function handles `user_confirmed`, `user_override`, and purges `unvetted` tags to prevent stale machine guesses from being treated as human input.
- It integrates with `imgtagplus.tags`, `imgtagplus.metadata`, and `imgtagplus.scanner` modules.

## Concepts
- orchestration pattern
- metadata sidecar
- human-in-the-loop feedback
- tagging taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
