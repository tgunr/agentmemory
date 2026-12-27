---
type: file_edit
title: Clarify XMP sidecar naming comment in e2e test
description: /private/tmp/e2e_run.py
resource: agentmemory://observation/obs_muqjliww_b5d9007474e1
tags: ["XMP sidecar files", "stem-based naming convention", "e2e test documentation", "file_edit"]
timestamp: 2026-10-02T05:48:37.757821+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

A documentation patch expanded an inline comment in the e2e test to explain that XMP sidecar files follow a stem-based naming convention (e.g., panel.png maps to panel.xmp). The edit applied cleanly and passed linting.

## Facts
- Replaced comment "# Sidecars + XMP for each format" with "# Sidecars + XMP for each format (XMP uses stem: panel.png → panel.xmp)" in /private/tmp/e2e_run.py
- Patch applied successfully; lint status ok
- Files modified: ["/private/tmp/e2e_run.py"]; resolved path: /private/tmp/e2e_run.py

## Concepts
- XMP sidecar files
- stem-based naming convention
- e2e test documentation

## Files
- `/private/tmp/e2e_run.py`

_Importance: 2 · Confidence: 1_
