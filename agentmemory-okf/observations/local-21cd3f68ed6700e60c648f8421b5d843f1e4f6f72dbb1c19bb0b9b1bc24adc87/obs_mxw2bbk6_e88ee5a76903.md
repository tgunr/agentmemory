---
type: file_edit
title: Update CLI dry-run test assertions
description: test_cli.py capture stdout, move 404 check, add failed check
resource: agentmemory://observation/obs_mxw2bbk6_e88ee5a76903
tags: ["pytest", "CLI testing", "stdout/stderr capture", "assertion refactoring", "file_edit"]
timestamp: 2026-12-20T16:30:32.262109+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

A patch modified test_cli.py so the CLI dry-run command captures stdout instead of discarding it. The 404 assertion moved from stderr to stdout, and a new assertion checks that stderr contains "failed". This indicates 404 messages now surface on stdout during dry-run mode.

## Facts
- Changed `code, _, err` to `code, out, err` to capture stdout from run()
- Moved `self.assertIn("404", err)` to `self.assertIn("404", out)`
- Added `self.assertIn("failed", err)` assertion
- Patch applied successfully; lint status ok
- File: /home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_cli.py

## Concepts
- pytest
- CLI testing
- stdout/stderr capture
- assertion refactoring

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/test_cli.py`

_Importance: 4 · Confidence: 1_
