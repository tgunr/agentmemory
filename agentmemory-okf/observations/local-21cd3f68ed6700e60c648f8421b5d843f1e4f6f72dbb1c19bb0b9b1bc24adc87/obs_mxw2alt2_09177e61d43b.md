---
type: file_edit
title: Changed scoring formula to constant value in html_extract.py
description: Patch applied to opportunity scanner HTML extraction scoring logic
resource: agentmemory://observation/obs_mxw2alt2_09177e61d43b
tags: ["file patch / text replacement", "scoring algorithm modification", "HTML extraction scoring", "file_edit"]
timestamp: 2026-12-20T16:29:58.886146+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

A patch operation modified the scoring calculation in html_extract.py, replacing a position-dependent formula (2.5 minus position times 0.01) with a constant score of 4.0. This affects how items are ranked in the opportunity scanner's HTML extraction. The change was applied successfully with no errors or lint issues.

## Facts
- Modified file: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py
- Changed line: score=2.5 - position * 0.01 replaced with score=4.0
- Tool: patch, status: ok, duration: 52ms
- Task ID: 3eee67bf-4fc3-4fe1-ae29-a918ecec4ac1
- Lint check passed with no output

## Concepts
- file patch / text replacement
- scoring algorithm modification
- HTML extraction scoring

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/opportunity_scanner/html_extract.py`

_Importance: 4 · Confidence: 1_
