---
type: CommandRun
title: E2E test results: 26 passed, 14 failed
description: imgtagplus E2E suite run
resource: agentmemory://observation/obs_muql2inc_336b3e52e7e0
tags: ["E2E testing", "tag pipeline", "sidecar files", "axis tags", "commandrun"]
timestamp: 2026-10-02T06:29:50.181899+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 7
confidence: 1
---
# Summary

E2E test run completed with 26 passing and 14 failing tests. Failures cluster around tag generation: sidecar files are not being written, category tags are empty (0 axes), and override/delete API calls fail because target axes have no current values. The root cause likely lies in the scan/tagging pipeline not populating axis values during the scan job.

## Facts
- 26 tests passed, 14 failed
- Scan job completion failed
- Sidecar files not written for panel.png, panel.svg, panel.dxf, panel_similar.dxf
- Category tags absent: 0 axes with keys for png, svg, dxf files
- PUT /api/tags/override returns 400: "axis geometry_kind has no current value to override"
- PUT /api/tags/delete returns 400: "axis output_intent has no current value to delete"
- Override not applied, not persisted after restart
- Feedback artifact not present in tag view (None)
- Re-scan failed

## Concepts
- E2E testing
- tag pipeline
- sidecar files
- axis tags

## Files
- `/tmp/imgtagplus-e2e/e2e_stdout.log`

_Importance: 7 · Confidence: 1_
