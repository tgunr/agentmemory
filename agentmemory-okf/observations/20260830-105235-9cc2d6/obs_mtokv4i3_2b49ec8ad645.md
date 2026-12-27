---
type: file_edit
title: Patched hermes-slash-command-dispatch quote handling notes
description: skill_manage patch applied to hermes-slash-command-dispatch
resource: agentmemory://observation/obs_mtokv4i3_2b49ec8ad645
tags: ["shell quoting / shlex escaping", "_substitute_quick_command_args", "quote nesting fix", "hermes slash command dispatch", "file_edit"]
timestamp: 2026-09-05T16:08:50.562622+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A skill_manage patch was applied to hermes-slash-command-dispatch to fix shell quoting bugs in _substitute_quick_command_args. The changes add try/except around shlex.split to handle unbalanced quotes, replace quoted template forms before bare ones to prevent quote-nesting breakout, and recommend running tests/tui_gateway/test_subprocess_encoding.py and tests/cli/test_quick_commands.py after patching. classify.py's stdin-JSON path was ruled out as the source of shell errors.

## Facts
- Skill: hermes-slash-command-dispatch; action: patch; result: success, 1 operation applied
- Wraps shlex.split(arg) in _substitute_quick_command_args with try/except, falling back to [arg] on ValueError from unbalanced quotes
- Fixes live-quote shatter: replaces whole quoted forms first ('"$1"', "'$1'", "'"$@"'", "'$@'") with shlex-quoted expansion before bare $1/$@ replacement
- classify.py stdin-JSON path is not the culprit; shell errors originate from dispatch
- Recommended test extraction: regex def _substitute_quick_command_args.*?(?=\ndef ) then exec in scratch namespace
- Relevant tests: tests/tui_gateway/test_subprocess_encoding.py, tests/cli/test_quick_commands.py

## Concepts
- shell quoting / shlex escaping
- _substitute_quick_command_args
- quote nesting fix
- hermes slash command dispatch

## Files
- `tests/tui_gateway/test_subprocess_encoding.py`
- `tests/cli/test_quick_commands.py`

_Importance: 5 · Confidence: 1_
