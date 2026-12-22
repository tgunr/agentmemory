---
type: FileRead
title: Probe tag-sidecar provenance pollution and set_at_utc
description: Verification script for imgtagplus scan feedback and sidecar merge
resource: agentmemory://observation/obs_muqj9ijw_db57b8d6ed03
tags: ["provenance pollution", "tag sidecar", "_refresh_scan_feedback", "merge_sidecar", "set_at_utc", "imgtagplus", "fileread"]
timestamp: 2026-10-02T05:39:17.417597+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 3
confidence: 1
---
# Summary

This probe tests whether derived machine tags contaminate confirmed user tags during rescanning in imgtagplus. It seeds one human-confirmed process tag plus derived process and geometry guesses, runs _refresh_scan_feedback, and inspects both user_tags and merged effective axes. The results matter because the contract requires machine output to stay distinguishable from human input and set_at_utc to be preserved.

## Facts
- The file is /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_pollution.py, a 44-line, 2005-byte Python verification probe.
- It checks whether _refresh_scan_feedback stamps plain derived axes into user_tags, i.e. provenance pollution; whether set_at_utc is preserved on demotion; and a pyproject addopts claim.
- It imports _refresh_scan_feedback from imgtagplus.app, read_tag_sidecar and write_tag_sidecar from imgtagplus.metadata, and build_feedback_artifact and merge_sidecar from imgtagplus.tags.
- It creates a temp directory and fake JPEG p.jpg, computes a SHA-256 file hash, and writes derived_tags with process ENGRAVE confidence 0.9 and geometry_kind TEXT_BLOCK confidence 0.8.
- It writes user_tags with process PROFILE_CUT, label Profile Cut, confirmed_by user, and set_at_utc 2026-10-01T20:07:00Z, then builds a feedback artifact from the file hash and those user_tags.
- It prints user_tags before rescan, rewrites derived_tags with process ENGRAVE confidence 0.95, calls _refresh_scan_feedback(im), then checks process confirmed_by, set_at_utc presence, whether geometry_kind leaks into user_tags, and the effective geometry_kind source from merge_sidecar.

## Concepts
- provenance pollution
- tag sidecar
- _refresh_scan_feedback
- merge_sidecar
- set_at_utc
- imgtagplus

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_pollution.py`

_Importance: 3 · Confidence: 1_
