---
type: FileRead
title: Read app.py orchestrator, tags.py merge_tags, metadata.py write_tag_sidecar
description: Inspection of scan feedback refresh, tag merging, and sidecar writing logic
resource: agentmemory://observation/obs_muqmi7uw_ae4ab1afe49b
tags: ["scan-time feedback refresh", "tag merge precedence", "sidecar metadata", "human override vs derived tags", "fileread"]
timestamp: 2026-10-02T07:10:02.309829+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Inspected the orchestrator's scan-time feedback refresh, the tag merge logic, and the sidecar writer entry point. The feedback refresh deliberately strips unvetted leftovers and only re-asserts genuine human input, while merge_tags combines derived/user/override/deletion inputs into an effective tag set. The metadata.py section was truncated in the terminal output.

## Facts
- app.py is the main orchestrator tying scanning, tagging, metadata writing, monitoring, and error handling into run()
- _refresh_scan_feedback(image_path) honors persisted human feedback at scan time and re-evaluates derived_tags through the feedback artifact
- _refresh_scan_feedback purges stale user_tags whose confirmed_by == "unvetted" even without a feedback artifact, to prevent stale unvetted tags outranking fresh analyzer output
- Only user_confirmed (re-asserted as confirmed_by "user") and user_override axes are persisted from resolved feedback; pure derived axes are skipped
- merge_tags in tags.py (~line 440) accepts derived_tags, user_tags, user_overrides, user_deletions and builds an effective dict; deletions normalized via _deletion_axis and None discarded
- write_tag_sidecar body in metadata.py (~line 257) was requested but output truncated before its full content

## Concepts
- scan-time feedback refresh
- tag merge precedence
- sidecar metadata
- human override vs derived tags

## Files
- `imgtagplus/app.py`
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
