---
type: task
title: Task: Create category tags for image files
description: Automating image classification for PNG, SVG, and DXF files
resource: agentmemory://observation/obs_muqltu0u_a4c160829625
tags: ["image classification", "tag persistence", "JSON sidecar", "feedback loop", "DXF conversion", "tag precedence", "task"]
timestamp: 2026-10-02T06:51:04.636962+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 8
confidence: 1
---
# Summary

The task involves developing an automated image classification system that supports PNG, SVG, and DXF files. A key technical requirement is implementing the persistence of 'derived tags' into a JSON sidecar to enable a feedback loop where user corrections influence future scans.

## Facts
- Target project: ~/Desktop/DXF/imgtagplus (to be forked/cloned)
- Workspace path: /Users/davec/Desktop/DXF/imgtagplus-fork
- Branch: feature/classification
- Requirement: Convert DXF/SVG to formats suitable for image analysis
- Requirement: Implement persistence for derived tags to allow user modification/deletion
- Precedence logic: user_confirmed > user_override > user_unvetted > derived
- Sidecar keys: derived_tags, user_tags, user_overrides, user_deletions, feedback_for_future_scans, file_hash
- Existing issue: `_refresh_scan_feedback` currently lacks a write path for `derived_tags`

## Concepts
- image classification
- tag persistence
- JSON sidecar
- feedback loop
- DXF conversion
- tag precedence

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/Desktop/DXF/image-classifier`

_Importance: 8 · Confidence: 1_
