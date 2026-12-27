---
type: file_edit
title: Removed unused `_inside` helper from html_extract.py
description: Dead-code cleanup in HtmlExtractor
resource: agentmemory://observation/obs_mxw2gyta_56a506a1e555
tags: ["dead code removal", "HTML parsing", "file_edit"]
timestamp: 2026-12-20T16:34:55.678076+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 2
confidence: 1
---
# Summary

Removed the unused `_inside` helper method from the HtmlExtractor class. The method checked whether a given tag was currently open on the parser's stack, but was no longer referenced anywhere, so it was deleted as dead code.

## Facts
- File: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- Removed method `_inside(self, tag: str) -> bool` which checked if a tag was open on self._stack
- Patch succeeded; lint status ok

## Concepts
- dead code removal
- HTML parsing

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 2 · Confidence: 1_
