---
type: Search
title: Search for tag merging, feedback, and threshold patterns
description: Searched *.py in imgtagplus for merge_sidecar, merge_tags, user_confirmed, 0.25 threshold, and related functions
resource: agentmemory://observation/obs_muqifczw_3184c1385969
tags: ["confidence threshold default 0.25", "user_tags user_deletions user_overrides feedback_for_future_scans metadata fields", "TUI threshold and max_tags inputs", "search"]
timestamp: 2026-10-02T05:15:50.536371+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

A broad regex search across the imgtagplus Python codebase found 224 matches for tag/feedback/threshold-related patterns, but output was truncated. The 0.25 confidence threshold appears consistently as a default in tui.py, tagger.py, and cli.py. metadata.py defines user-facing tag/deletion/override/feedback fields. No direct matches for merge_sidecar, merge_tags, apply_feedback_at_scan, build_feedback_artifact, or deletion axis functions were shown in the truncated results.

## Facts
- Search pattern included def merge_sidecar, def merge_tags, user_confirmed, user_override, user_unvetted, UNCATEGORIZED, def apply_feedback_at_scan, def build_feedback_artifact, def _deletion_axis, def make_deletion, def make_user_tag, def make_override, confidence.*0\.25, 0\.25, def validate_axis_key, def normalize_axis
- tui.py lines 238-278: TUI has threshold Input defaulting to \"0.25\" and max_tags Input defaulting to \"20\"; threshold parsed with fallback 0.25
- tagger.py line 244: tag_single_image signature has threshold: float = 0.25, max_tags: int = 20
- cli.py line 52: _wait_for_server_ready uses delay=0.25; line 197: threshold=0.25 in Namespace; line 275: CLI --threshold argument default=0.25 with help text
- metadata.py lines 207-212: defines fields derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Total count 224 matches, results truncated with hint to use offset=50 or narrow pattern

## Concepts
- confidence threshold default 0.25
- user_tags user_deletions user_overrides feedback_for_future_scans metadata fields
- TUI threshold and max_tags inputs

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/cli.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
