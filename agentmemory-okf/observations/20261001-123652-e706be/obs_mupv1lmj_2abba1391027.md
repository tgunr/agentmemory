---
type: file_edit
title: Fix test image path to use work_dir instead of sandbox_root
description: Replace all sandbox_root / "photo.jpg" with work_dir / "photo.jpg" in test_server_tagging.py
resource: agentmemory://observation/obs_mupv1lmj_2abba1391027
tags: ["pytest fixture path resolution", "test isolation", "Python pathlib Path / operator", "imgtagplus-fork", "file_edit"]
timestamp: 2026-10-01T18:21:17.369418+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

A patch replaced references to sandbox_root with work_dir for the test photo.jpg path in the taggings test suite. This ensures tests write to the per-test temporary work directory rather than a sandbox root, likely fixing fixture path resolution. The edit passed lint cleanly.

## Facts
- Patched /Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py replacing sandbox_root / "photo.jpg" with work_dir / "photo.jpg"
- Applied with replace_all: true, affecting 5 tests: test_start_tagging_clamps_threshold_and_max_tags, test_start_tagging_passes_manual_accelerator, test_done_event_reports_empty_scan_when_no_images_processed, test_done_event_reports_failed_when_worker_crashes, test_done_event_reports_failed_when_worker_returns_nonzero
- Patch succeeded, lint status ok with no output

## Concepts
- pytest fixture path resolution
- test isolation
- Python pathlib Path / operator
- imgtagplus-fork

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/test_server_tagging.py`

_Importance: 4 · Confidence: 1_
