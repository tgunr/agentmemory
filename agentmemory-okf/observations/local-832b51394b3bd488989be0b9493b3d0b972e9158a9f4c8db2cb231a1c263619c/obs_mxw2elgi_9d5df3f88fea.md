---
type: file_edit
title: Add short-token guard and remove redundant sort in topic scoring
description: Patch applied to opportunity_scanner/scoring.py
resource: agentmemory://observation/obs_mxw2elgi_9d5df3f88fea
tags: ["topic matching", "keyword scoring", "ordered Mapping", "short-token filter", "file_edit"]
timestamp: 2026-12-20T16:33:05.058106+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A patch edited scoring.py to filter out lone very short keyword matches (under 3 characters) as likely ambiguous prose, and removed an explicit sort call since the topics Mapping preserves insertion order. The edit succeeded cleanly with no lint errors.

## Facts
- Added guard: skip a single matched keyword if its stripped length is under 3 chars, treating tokens like "ai" or "3d" as ambiguous prose rather than real topic matches.
- Removed explicit matches.sort(...) because the topics Mapping already preserves insertion order, making matches already in config order.
- File modified: /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/scoring.py
- Patch status: ok; lint status: ok; no errors.

## Concepts
- topic matching
- keyword scoring
- ordered Mapping
- short-token filter

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/scoring.py`

_Importance: 5 · Confidence: 1_
