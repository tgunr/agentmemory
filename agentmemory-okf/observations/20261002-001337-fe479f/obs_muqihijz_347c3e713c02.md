---
type: FileRead
title: Read imgtagplus/metadata.py
description: Examining XMP and JSON sidecar management logic
resource: agentmemory://observation/obs_muqihijz_347c3e713c02
tags: ["XMP sidecar", "Adobe metadata", "dc:subject", "taxonomy JSON", "sidecar management", "fileread"]
timestamp: 2026-10-02T05:17:31.053114+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The user is inspecting the metadata management implementation. This file is responsible for the dual-sidecar strategy: XMP for DAM compatibility and JSON for internal tool state.

## Facts
- The module handles Adobe-compatible XMP sidecar files (.xmp).
- Tags are stored in the <dc:subject> field.
- It also manages a separate <.imgtagplus.json> taxonomy sidecar for internal bookkeeping (derived_tags, feedback_for_future_scans).
- The XMP writer supports merging tags with existing ones unless the overwrite flag is set.

## Concepts
- XMP sidecar
- Adobe metadata
- dc:subject
- taxonomy JSON
- sidecar management

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
