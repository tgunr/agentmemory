---
type: Search
title: Search for 'feedback' in metadata_view.py
description: Exploring sidecar file metadata structures
resource: agentmemory://observation/obs_muqm53qk_054ff9c86bae
tags: ["XMP sidecar", "JSON sidecar", "taxonomy JSON", "read-modify-write", "metadata management", "search"]
timestamp: 2026-10-02T06:59:50.442291+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The search identified how user feedback and tag modifications are persisted in the .imgtagplus.json sidecar file. This file acts as internal bookkeeping to separate metadata intended for DAM systems (XMP) from internal analyzer state.

## Facts
- /tmp/metadata_view.py manages both XMP sidecars and .imgtagplus.json taxonomy sidecars.
- The 'feedback_for_future_scans' key is an owned field in the JSON sidecar.
- The JSON sidecar stores derived_tags, user_tags, deletions, and overrides.
- The system uses a read-modify-write pattern to preserve non-owned keys in the sidecar.

## Concepts
- XMP sidecar
- JSON sidecar
- taxonomy JSON
- read-modify-write
- metadata management

## Files
- `/tmp/metadata_view.py`

_Importance: 5 · Confidence: 1_
