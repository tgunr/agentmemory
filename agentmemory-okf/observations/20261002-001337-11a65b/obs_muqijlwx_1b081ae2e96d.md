---
type: FileRead
title: Read imgtagplus/metadata.py
description: Inspecting metadata parsing and concurrency mechanisms
resource: agentmemory://observation/obs_muqijlwx_1b081ae2e96d
tags: ["XMP parsing", "thread safety", "re-entrant locks", "sidecar files", "RDF namespaces", "concurrency control", "fileread"]
timestamp: 2026-10-02T05:19:08.718780+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

The user read a section of metadata.py to understand how image tags are extracted from XMP and how concurrency is handled via image-specific RLocks. It also reveals the structure of the JSON sidecar files used for taxonomy storage.

## Facts
- The module implements XMP parsing for dc:subject tags using RDF namespaces.
- Uses a per-image re-entrant lock (_IMAGE_LOCKS) keyed by resolved path to prevent race conditions during sidecar read-modify-write operations.
- Implements a JSON sidecar system using the suffix ".imgtagplus.json".
- Defines specific owned keys for the sidecar: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, and feedback_for_future_scans.

## Concepts
- XMP parsing
- thread safety
- re-entrant locks
- sidecar files
- RDF namespaces
- concurrency control

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
