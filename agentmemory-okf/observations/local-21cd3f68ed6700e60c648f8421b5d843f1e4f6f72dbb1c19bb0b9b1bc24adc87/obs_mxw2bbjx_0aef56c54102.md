---
type: file_edit
title: Added assertions to WebCollector test
description: Applied patch to /home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_web.py
resource: agentmemory://observation/obs_mxw2bbjx_0aef56c54102
tags: ["pytest assertions", "WebCollector test", "report capping and filtering logic", "file_edit"]
timestamp: 2026-12-20T16:30:32.253620+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A patch was applied to tests/test_web.py to strengthen assertions on the WebCollector dry-run report. Two new checks were added: items_filtered >= 1 (the promo post) and items_capped >= 1 (the second match), complementing an existing cap-warning assertion.

## Facts
- Patch added `self.assertGreaterEqual(report.items_filtered, 1)  # the promo post`
- Patch added `self.assertGreaterEqual(report.items_capped, 1)  # the second match`
- Edit applied near line 102 of test_web.py
- Task ID: 3eee67bf-4fc3-4fe1-ae29-a918ecec4ac1; tool call ID: call_23ea781f264e940d5edefaca
- Operation succeeded in 88ms with lint status ok

## Concepts
- pytest assertions
- WebCollector test
- report capping and filtering logic

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_web.py`

_Importance: 5 · Confidence: 1_
