---
type: CommandRun
title: E2E suite run failed after scan job exit code 2
description: imgtagplus-fork end-to-end test: 26 passed, 14 failed
resource: agentmemory://observation/obs_muqk77gz_04cae6dfd923
tags: ["E2E testing", "scan failure", "sidecar generation", "category tags", "commandrun"]
timestamp: 2026-10-02T06:05:29.358729+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

The end-to-end test completed, but the scan job exited with code 2, causing missing sidecars, missing category tags, and downstream override, deletion, persistence, and feedback checks to fail. XMP writes, user tag persistence, malformed-input handling, and validation behavior still passed.

## Facts
- Command exited with overall status 1 after running /tmp/e2e_run.py.
- Scan job failed with message "Job exited with code 2."
- Sidecar files were not written for panel.png, panel.svg, panel.dxf, and panel_similar.dxf.
- XMP files were written for panel.png, panel.svg, panel.dxf, and panel_similar.dxf.
- Category tag checks returned 0 axes for panel.png, panel.svg, and panel.dxf.
- PUT /api/tags/override failed because geometry_kind had no current value to override.
- PUT /api/tags/delete failed because output_intent had no current value to delete.
- Feedback artifact was None in the tag view.
- Re-scan also failed with the same scan job failure.
- Malformed inputs were skipped cleanly and invalid tag operations returned 400 as expected.

## Concepts
- E2E testing
- scan failure
- sidecar generation
- category tags

## Files
- `/tmp/e2e_run.py`
- `/tmp/imgtagplus-e2e/e2e_stdout.log`

_Importance: 6 · Confidence: 1_
