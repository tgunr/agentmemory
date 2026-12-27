---
type: file_edit
title: Unreachable return inserted in methods_prompt.py
description: Patch added dead code before existing return; dedented second return causing Pyright undefined variable errors
resource: agentmemory://observation/obs_muokn9gf_47d80a1ee306
tags: ["dead code", "unreachable statement", "Pyright linting", "reportUndefinedVariable", "Python scope", "file_edit"]
timestamp: 2026-09-30T20:42:26.076414+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch inserted an unreachable `return _ok(rid, {"status": "streaming"})` statement before the existing `return _ok(rid, {"status": "streaming", "bang": True})` in methods_prompt.py, and dedented the second return to column 4. This created dead code and caused Pyright to report "_ok" is not defined at both lines, likely because the dedented return is now outside the scope where _ok is defined. The edit succeeded but introduced real bugs.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Patch replaced `return _ok(rid, {"status": "streaming", "bang": True})` with two lines: an unreachable `return _ok(rid, {"status": "streaming"})` followed by the original return dedented to 4 spaces
- First return is now dead code (unreachable) because it precedes another return in the same block
- Pyright reports ERROR at lines 600 and 601: "_ok" is not defined [reportUndefinedVariable]
- Lint status reported as "ok" despite LSP diagnostics introducing errors
- Edit occurred around line 597 in the file, near session cwd and _append_line definitions

## Concepts
- dead code
- unreachable statement
- Pyright linting
- reportUndefinedVariable
- Python scope

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
