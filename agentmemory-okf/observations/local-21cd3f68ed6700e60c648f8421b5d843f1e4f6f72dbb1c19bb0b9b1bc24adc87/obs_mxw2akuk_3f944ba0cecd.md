---
type: file_edit
title: Update stack tuple unpacking in html_extract.py helpers
description: Patch applied to _inside() and _skipping() methods
resource: agentmemory://observation/obs_mxw2akuk_3f944ba0cecd
tags: ["Python parser stack tuple unpacking", "HTML extraction", "file_edit"]
timestamp: 2026-12-20T16:29:57.644057+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A patch updated two helper methods in html_extract.py to unpack tuple entries from self._stack instead of treating them as plain tags. This indicates the stack now stores (tag, _, _) tuples rather than bare strings, requiring iteration with unpacking in both _inside() and _skipping(). The change is localized to helper logic and passed lint checks.

## Facts
- Changed _inside() from `tag in self._stack` to `any(open_tag == tag for open_tag, _, _ in self._stack)`
- Changed _skipping() from `any(tag in _SKIP_UNLESS_MAIN for tag in self._stack)` to `any(tag in _SKIP_UNLESS_MAIN for tag, _, _ in self._stack)`
- File: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- Patch succeeded with lint status ok

## Concepts
- Python parser stack tuple unpacking
- HTML extraction

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 5 · Confidence: 1_
