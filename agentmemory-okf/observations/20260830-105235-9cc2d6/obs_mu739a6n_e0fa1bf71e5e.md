---
type: file_write
title: Regression tests for quick-command $1/$@ substitution
description: post_tool_call hook after writing test_quick_command_args.py
resource: agentmemory://observation/obs_mu739a6n_e0fa1bf71e5e
tags: ["quick-command argument substitution ($1 / $@)", "regression tests", "shlex shell quoting fallback", "dispatch call sites", "file_write"]
timestamp: 2026-09-18T15:03:35.372016+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A regression test file was created to lock the shared substitute_quick_command_args helper and verify all three quick-command dispatch call sites still invoke it. This follows an upstream refactor that silently dropped substitution from cli.py, gateway/run_inbound.py, and tui_gateway/methods_tools.py, breaking prompt-argument commands.

## Facts
- Wrote /Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py (3153 bytes, dirs created, verified, lint ok)
- Tests substitute_quick_command_args from hermes_cli.quick_command_args
- Covers $1 and $@ substitution in double-quoted, single-quoted, bare, metacharacter, empty-arg, and unbalanced-quote cases
- Source-level assertions lock three dispatch call sites: cli.py, gateway/run_inbound.py, tui_gateway/methods_tools.py
- Motivation: a 2026-09-18 upstream refactor silently removed substitution from all three sites, breaking quick commands taking prompt arguments (/classify, /apply...)

## Concepts
- quick-command argument substitution ($1 / $@)
- regression tests
- shlex shell quoting fallback
- dispatch call sites

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
