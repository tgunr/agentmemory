---
type: file_write
title: Create regression tests for quick command argument substitution
description: Fixing broken $1/$@ expansion in tui_gateway and cli dispatch
resource: agentmemory://observation/obs_mu6xda8a_39cb726835ef
tags: ["argument substitution", "shell quoting", "regression testing", "subshell expansion", "quick_command_args", "file_write"]
timestamp: 2026-09-18T12:18:44.361188+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 7
confidence: 1
---
# Summary

Created a new test file to prevent regressions in how quick commands (like /classify, /route) handle user prompt arguments. The tests ensure that placeholders like $1 and $@ are correctly expanded and safely quoted before being passed to subprocesses.

## Facts
- Regression identified where $1 and $@ expansion was lost during tui_gateway refactor.
- The helper function `substitute_quick_command_args` in `hermes_cli.quick_command_args` is the source of truth for expansion.
- Tests cover $1 (single argument) and $@ (word-split) semantics.
- Tests verify shell-safe quoting for special characters and nested quotes.
- A behavioral test ensures `tui_gateway._dispatch_quick` correctly utilizes the helper.

## Concepts
- argument substitution
- shell quoting
- regression testing
- subshell expansion
- quick_command_args

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`

_Importance: 7 · Confidence: 1_
