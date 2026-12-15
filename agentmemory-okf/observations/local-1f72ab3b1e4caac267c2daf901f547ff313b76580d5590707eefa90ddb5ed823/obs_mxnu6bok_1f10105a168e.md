---
type: file_edit
title: Update manifest key generation logic
description: Fixing duplicate key collisions in batch_complexity.py
resource: agentmemory://observation/obs_mxnu6bok_1f10105a168e
tags: ["key collision prevention", "manifest generation", "Python string formatting", "file_edit"]
timestamp: 2026-12-14T22:20:32.804664+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 6
confidence: 1
---
# Summary

The manifest entry key was being generated using only the design name, causing collisions for different file types of the same design. The logic was updated to include subdirectory and filename to ensure uniqueness.

## Facts
- Changed key generation from using only design name to using a combination of category name, subdir, and filename.
- This prevents collisions when multiple files (e.g., .dxf and .jpg) share the same design name within a category.
- Used .get() with defaults for 'subdir' and 'file' to ensure robustness.

## Concepts
- key collision prevention
- manifest generation
- Python string formatting

## Files
- `/Users/davec/Desktop/DXF/cost/batch_complexity.py`

_Importance: 6 · Confidence: 1_
