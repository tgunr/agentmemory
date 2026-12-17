---
type: Search
title: Search for feedback and sidecar metadata patterns
description: Searching for XMP and JSON sidecar metadata management logic
resource: agentmemory://observation/obs_muqm4ydv_909885a9d353
tags: ["XMP sidecar", "metadata management", "taxonomy JSON", "dc:subject", "feedback_for_future_scans", "search"]
timestamp: 2026-10-02T06:59:43.501399+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The search identified the implementation details for sidecar file management. It revealed how the system distinguishes between public XMP metadata for DAMs and private JSON metadata for internal feedback and taxonomy.

## Facts
- The file /tmp/metadata_view.py handles XMP sidecar generation for Adobe compatibility.
- The system uses an .imgtagplus.json sidecar for internal bookkeeping, including 'derived_tags' and 'feedback_for_future_scans'.
- XMP sidecars store keywords in the 'dc:subject' field.
- The JSON sidecar is kept separate from XMP to prevent DAM software from seeing internal metadata.

## Concepts
- XMP sidecar
- metadata management
- taxonomy JSON
- dc:subject
- feedback_for_future_scans

## Files
- `/tmp/metadata_view.py`

_Importance: 5 · Confidence: 1_
