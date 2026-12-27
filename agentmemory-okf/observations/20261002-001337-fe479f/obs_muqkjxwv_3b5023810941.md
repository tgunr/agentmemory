---
type: FileRead
title: imgtagplus E2E results: scan and rescan failed
description: results.json shows partial passes alongside exit-code-2 scan jobs
resource: agentmemory://observation/obs_muqkjxwv_3b5023810941
tags: ["end-to-end testing", "XMP sidecar", "file tagging", "job failure", "fileread"]
timestamp: 2026-10-02T06:15:23.500627+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

The E2E run partially succeeded: several tagging and XMP checks passed, but both scan and rescan jobs exited with code 2. User-confirmed tags persisted for panel.png, while DXF viewing after restart showed no axes.

## Facts
- scan_final status is failed: job exited with code 2 after 2 seconds
- rescan_final status is failed: job exited with code 2 after 1 second
- tags_after_edit confirms process axis as PROFILE_CUT (Profile Cut) for panel.png hash 94ed97bd47a5f60a4be6f77fb7bbc28222f50685b171d0cc55fb4f0296f7e076
- sidecar before restart stores user_tags process PROFILE_CUT and feedback pattern 94ED97BD*
- dxf_view_after_restart shows empty axes for panel.dxf hash 203686ff1c221b4f4681ec5ec28520e04354b73e486811c35245e5a62261d4fc
- temp_dirs_after contains imgtagplus-dxf-5x155ct1
- passed checks include server health, tagging endpoint acceptance, XMP writes, and malformed-file skipping

## Concepts
- end-to-end testing
- XMP sidecar
- file tagging
- job failure

## Files
- `/tmp/imgtagplus-e2e/results.json`

_Importance: 6 · Confidence: 1_
