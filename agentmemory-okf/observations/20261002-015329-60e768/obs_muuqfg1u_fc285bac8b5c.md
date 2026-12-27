---
type: file_edit
title: Fix variable name typo in qc-check.py
description: Patch changed len(cpy) to len(copy) in print statement
resource: agentmemory://observation/obs_muuqfg1u_fc285bac8b5c
tags: ["bug fix", "variable name typo", "file comparison", "file_edit"]
timestamp: 2026-10-05T04:10:56.128138+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A patch fixed a variable name typo in /tmp/qc-check.py, changing len(cpy) to len(copy) in a print statement that reports line counts and identity between two files. The edit resolves an undefined variable reference so the script can correctly compare the live and copy file contents. Lint passed with no errors.

## Facts
- File edited: /private/tmp/qc-check.py (resolved from /tmp/qc-check.py)
- Changed undefined variable cpy to copy in line: % (len(live), len(copy), live == copy)
- Patch applied successfully with lint status ok and empty output
- Script compares CFG and CPY files, reporting line counts and whether they are identical

## Concepts
- bug fix
- variable name typo
- file comparison

## Files
- `/private/tmp/qc-check.py`

_Importance: 5 · Confidence: 1_
