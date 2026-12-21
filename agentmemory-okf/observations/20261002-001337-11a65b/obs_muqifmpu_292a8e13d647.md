---
type: FileRead
title: Read tag factory functions in imgtagplus/tags.py
description: Lines 300-400+ of tags.py showing tag record constructors
resource: agentmemory://observation/obs_muqifmpu_292a8e13d647
tags: ["tag factory functions", "derived tags", "user tags", "confidence validation", "imgtagplus", "fileread"]
timestamp: 2026-10-02T05:16:03.135039+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 3
confidence: 1
---
# Summary

Read a section of imgtagplus/tags.py containing factory functions for validated tag records. The code enforces a contract where derived tags carry confidence but not confirmed_by, while user tags carry confirmed_by and set_at_utc but not confidence. Deletion and override records track axis-level changes with timestamps for undo functionality.

## Facts
- Read lines 300-400+ including confidence validation: rejects NaN and values outside [0, 1]
- _utc_now_iso() returns current UTC ISO timestamp with microseconds removed
- make_derived_tag() builds records with key, label, confidence; must NOT carry confirmed_by
- make_user_tag() builds records with key, label, confirmed_by, set_at_utc; must NOT carry confidence
- make_deletion() records axis deletions with optional old key and set_at_utc for undo support
- make_override() records axis overrides with old/new keys, reason, and set_at_utc

## Concepts
- tag factory functions
- derived tags
- user tags
- confidence validation
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
