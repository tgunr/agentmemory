---
type: FileRead
title: Read regression test for quick-command $1/$@ argument substitution
description: test_quick_command_args.py locks helper behavior and three call sites
resource: agentmemory://observation/obs_muf7pq67_99d0a066fb61
tags: ["quick command argument substitution", "shell quoting", "shlex.split", "shlex.quote", "regression test", "arg substitution $1 $@", "substitute_quick_command_args", "fileread"]
timestamp: 2026-09-24T07:30:30.457417+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

This test file is a regression lock for the quick-command argument substitution bug introduced by a 2026-09-18 refactor. It verifies the shared substitute_quick_command_args helper both behaviorally (through a real shell, handling quoting, $@ splitting, and empty args) and structurally (asserting the helper call exists in all three dispatch sites). Reading it clarifies the required integration points for any fix or refactor.

## Facts
- Test file: /Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py (89 lines)
- Regression origin: 2026-09-18 upstream refactor (HEAD 01382698fc) removed substitution so exec-type quick_commands ran raw templates with shell=True and $1/$@ expanded to nothing
- Shared helper is hermes_cli.quick_command_args.substitute_quick_command_args
- Three required dispatch sites: tui_gateway/methods_tools.py (_dispatch_quick), gateway/run_inbound.py (_hm_run_exec_quick_command), cli.py (_run_quick_command)
- Tests execute probe commands through real /bin/sh with shell=True to verify round-trip argv
- Helper behavior tests cover double-quoted, single-quoted, and bare $1 placeholders; $@ word splitting via shlex.split/shlex.quote; empty arg passes template through unchanged; multiple placeholders; no-placeholder noop
- Shell-hostile prompt fixture includes backticks, $HOME, apostrophe, quoted word, @url
- Call-site tests are source-level string assertions that fail if a refactor drops the helper integration

## Concepts
- quick command argument substitution
- shell quoting
- shlex.split
- shlex.quote
- regression test
- arg substitution $1 $@
- substitute_quick_command_args

## Files
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 4 · Confidence: 1_
