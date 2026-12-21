---
type: FileRead
title: Read image classification resolution logic in tags.py
description: Lines 381+ show precedence rules for user vs derived tags
resource: agentmemory://observation/obs_muq2ce2p_55652fc97da9
tags: ["classification precedence", "tag resolution", "derived tags confidence threshold", "user deletions sticky", "fileread"]
timestamp: 2026-10-01T21:45:38.107888+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Read the effective classification resolver in tags.py, which implements a four-tier precedence system for image tag axes. User-confirmed tags win, followed by overrides, then unvetted user tags, then derived tags above confidence threshold. Deletions by users are sticky and suppress derived re-emission. The function returns an empty dict when no classification survives.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Function resolves effective classification for one image across AXES
- Precedence: user_tags confirmed_by="user" > user_overrides > user_tags unvetted/taxonomy_owner > derived_tags above threshold
- User deletions are sticky: deleted axes are dropped and not re-emitted from derived tags
- Returns {} when nothing survives; no UNCATEGORIZED placeholder is synthesized
- DERIVED_CONFIDENCE_THRESHOLD filters derived records below cutoff

## Concepts
- classification precedence
- tag resolution
- derived tags confidence threshold
- user deletions sticky

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
