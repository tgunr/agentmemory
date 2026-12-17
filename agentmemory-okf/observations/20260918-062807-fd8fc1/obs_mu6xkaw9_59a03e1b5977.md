---
type: file_edit
title: Add test case for unbalanced quotes in command args
description: Testing robust argument substitution in quick command dispatch
resource: agentmemory://observation/obs_mu6xkaw9_59a03e1b5977
tags: ["shell argument substitution", "shlex parsing", "edge case handling", "unbalanced quotes", "file_edit"]
timestamp: 2026-09-18T12:24:11.813609+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The edit adds a regression test to ensure that the quick command argument substitution helper handles unbalanced quotes or apostrophes gracefully. This prevents shell-parsing errors when users provide natural language input containing single quotes.

## Facts
- Added test_unbalanced_quote_in_arg_does_not_crash to test_quick_command_args.py
- The test verifies that natural language prompts containing apostrophes (e.g., "what's") do not cause shlex.split to crash
- Ensures substitute_quick_command_args falls back to whitespace splitting when shlex fails

## Concepts
- shell argument substitution
- shlex parsing
- edge case handling
- unbalanced quotes

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`

_Importance: 5 · Confidence: 1_
