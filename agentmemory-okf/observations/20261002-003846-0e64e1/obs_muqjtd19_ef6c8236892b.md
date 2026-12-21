---
type: file_edit
title: Add user_override handling and sidecar override persistence
description: Modified tag write-back logic in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py
resource: agentmemory://observation/obs_muqjtd19_ef6c8236892b
tags: ["sidecar metadata persistence", "user tags and user overrides", "taxonomy axis validation", "feedback application at scan", "file_edit"]
timestamp: 2026-10-02T05:54:43.385856+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 6
confidence: 1
---
# Summary

Replaced unconditional "unvetted" tag stamping with source-aware logic: confirmed user feedback survives as human-asserted tags and clears deletions, while override records are persisted to the sidecar. The edit introduces a call to make_override which Pyright reports as undefined, indicating a possible missing import or definition.

## Facts
- Patched app.py to branch on record source field when writing feedback tags
- user_confirmed sources are restamped with confirmed_by "user" and clear any existing override for that axis
- user_override sources create overrides via make_override(canonical_axis, old, key, reason="")
- write_tag_sidecar now accepts user_overrides parameter alongside user_tags
- LSP diagnostic: make_override is not defined (reportUndefinedVariable) at line 101

## Concepts
- sidecar metadata persistence
- user tags and user overrides
- taxonomy axis validation
- feedback application at scan

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 6 · Confidence: 1_
