---
type: file_edit
title: Precompute main and skip flags on tag stack push
description: html_extract.py stack entries now store (tag, is_main, is_skip) tuples
resource: agentmemory://observation/obs_mxw2al7j_d9234b8628dc
tags: ["HTML tag stack", "main landmark detection", "skip tag classification", "code refactoring", "file_edit"]
timestamp: 2026-12-20T16:29:58.111141+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A patch modified html_extract.py so that tag stack entries are now tuples containing the tag name plus precomputed boolean flags for whether the tag is a main landmark or should always be skipped. This avoids re-evaluating the main/skip conditions later and centralizes the classification logic at push time. The edit passed lint checks.

## Facts
- Changed self._stack.append(tag) to self._stack.append((tag, is_main, is_skip))
- is_main computed as tag in _MAIN_TAGS or attrs_d.get("role", "").lower() == "main"
- is_skip computed as tag in _SKIP_ALWAYS
- Main depth and skip depth increments now use the precomputed is_main/is_skip flags
- Patch applied successfully with lint status ok
- File path: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py

## Concepts
- HTML tag stack
- main landmark detection
- skip tag classification
- code refactoring

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 5 · Confidence: 1_
