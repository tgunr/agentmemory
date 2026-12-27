---
type: CommandRun
title: Inspected feedback refresh logic and taxonomy concepts
description: Viewed imgtagplus/app.py lines 45-94 and tags.py lines 150-256
resource: agentmemory://observation/obs_muqiupy4_5cf3b991a703
tags: ["scan-time feedback resolution", "human feedback persistence", "taxonomy concept vocabulary", "XMP sidecar metadata", "unvetted user tags", "commandrun"]
timestamp: 2026-10-02T05:27:47.161824+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The agent inspected source code in two files to understand how human feedback persists across scans and how taxonomy concepts are structured. The _refresh_scan_feedback function implements scan-time feedback resolution that preserves human decisions while allowing unvetted derived tags to populate. The tags.py file reveals the concept/theme vocabulary used for image classification.

## Facts
- _refresh_scan_feedback in imgtagplus/app.py honors persisted human feedback at scan time; a rescan must not resurrect deleted axes nor clobber confirmed/overridden axes with fresh analyzer guesses
- Surviving axes are persisted as unvetted user tags via write_tag_sidecar, losing to genuine human input but outranking fresh derived guesses
- Function reads sidecar via read_tag_sidecar, retrieves feedback_for_future_scans and derived_tags, resolves via apply_feedback_at_scan, and never aborts a scan on failure
- imgtagplus/tags.py lines 150-256 list concept/theme taxonomy terms including travel, adventure, nature, wildlife, technology, art, culture, business, family, spirituality, luxury, and many others
- tags.py also begins the taxonomy axes definition section after the concept list

## Concepts
- scan-time feedback resolution
- human feedback persistence
- taxonomy concept vocabulary
- XMP sidecar metadata
- unvetted user tags

## Files
- `imgtagplus/app.py`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
