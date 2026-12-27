---
type: file_edit
title: Added skip_depth check to boilerplate detection
description: html_extract.py anchor dictionary boilerplate field
resource: agentmemory://observation/obs_mxw2c66b_5db9c73d0a6e
tags: ["boilerplate detection", "HTML extraction", "skip depth tracking", "file_edit"]
timestamp: 2026-12-20T16:31:11.939478+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A patch edited html_extract.py to extend boilerplate detection: an anchor is now marked boilerplate if either self._skip_depth > 0 (inside a skipped region) or any boilerplate hint matches the element classes. This ensures content nested within skipped elements is also flagged as boilerplate, not just elements matching class-name hints. The edit succeeded with clean lint output.

## Facts
- Modified /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- Changed boilerplate condition from any(hint in classes for hint in _BOILERPLATE_HINTS) to self._skip_depth > 0 or any(hint in classes for hint in _BOILERPLATE_HINTS)
- Patch applied successfully via patch tool, lint status ok, no errors
- Change at line 166-168 in the self._anchor dictionary construction

## Concepts
- boilerplate detection
- HTML extraction
- skip depth tracking

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 5 · Confidence: 1_
