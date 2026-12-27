---
type: file_edit
title: Fixed HTML tag closing logic in html_extract.py
description: Patch updated tag stack to store (tag, was_main, was_skip) tuples so depth counters decrement correctly on tag close
resource: agentmemory://observation/obs_mxw2ali6_40225597fcb4
tags: ["HTML parsing", "tag stack", "depth tracking", "tuple unpacking", "Python", "file_edit"]
timestamp: 2026-12-20T16:29:58.494007+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 6
confidence: 1
---
# Summary

A patch updated the HTML parser's tag-closing logic so the stack stores tuples tracking whether each tag is a main or skipped element, allowing correct depth-counter decrements on close even for unbalanced markup. The patch applied cleanly and lint passed.

## Facts
- Patched /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py successfully; lint status ok with no output
- Changed condition from if tag in self._stack to if any(open_tag == tag for open_tag, _, _ in self._stack) because stack elements are now tuples of (open_tag, was_main, was_skip)
- Unpacking changed to open_tag, was_main, was_skip = self._stack.pop() and decrements self._main_depth and self._skip_depth based on the flags, instead of membership tests against _MAIN_TAGS and _SKIP_ALWAYS
- Moved the body depth decrement before the matching-tag break so it fires even when closing the matching tag
- Comment retained: closes back to the matching tag, tolerates unbalanced markup

## Concepts
- HTML parsing
- tag stack
- depth tracking
- tuple unpacking
- Python

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 6 · Confidence: 1_
