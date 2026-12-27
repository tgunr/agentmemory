---
type: file_edit
title: Patch html_extract.py anchor heading logic
description: Use accumulated heading parts when a heading tag is active
resource: agentmemory://observation/obs_mxw2dmj6_bb09fa468b40
tags: ["HTML extraction", "heading context tracking", "whitespace collapsing", "file_edit"]
timestamp: 2026-12-20T16:32:19.794244+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A conditional was added to the anchor construction so that when a heading tag is currently being processed, the heading text is built by collapsing whitespace over joined _heading_parts instead of using the stale _current_heading value. This preserves the in-progress heading context for anchors encountered inside a heading element.

## Facts
- File: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- Changed anchor "heading" field from self._current_heading to collapse_whitespace(" ".join(self._heading_parts)) when self._heading_tag is truthy, else self._current_heading
- Patch applied successfully; lint status ok

## Concepts
- HTML extraction
- heading context tracking
- whitespace collapsing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 5 · Confidence: 1_
