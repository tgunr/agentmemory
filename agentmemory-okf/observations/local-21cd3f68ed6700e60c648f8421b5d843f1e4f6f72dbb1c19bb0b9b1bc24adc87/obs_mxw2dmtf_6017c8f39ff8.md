---
type: file_edit
title: Clear current heading on heading scope end tags in html_extract.py
description: Added elif branch in end-tag handler for _HEADING_SCOPE_END
resource: agentmemory://observation/obs_mxw2dmtf_6017c8f39ff8
tags: ["HTML heading extraction", "heading scope", "context reset", "file_edit"]
timestamp: 2026-12-20T16:32:20.163354+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The end-tag handler was extended so that encountering a heading-scope-ending tag clears the current heading, preventing stale heading context from leaking into subsequent content. This complements the existing heading-capture logic that runs when a heading tag itself closes.

## Facts
- File: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- When a heading tag closes, _current_heading is set to the collapsed heading text (up to 200 chars)
- New behavior: when a tag in _HEADING_SCOPE_END closes, _current_heading is reset to empty string
- Patch applied successfully with no lint errors

## Concepts
- HTML heading extraction
- heading scope
- context reset

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 5 · Confidence: 1_
