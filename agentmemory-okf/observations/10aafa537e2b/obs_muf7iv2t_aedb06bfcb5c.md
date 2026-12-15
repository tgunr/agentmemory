---
type: discovery
title: Verify quick-command argument substitution implementation
description: Reviewing git diff and new file logic for $1/$@ expansion
resource: agentmemory://observation/obs_muf7iv2t_aedb06bfcb5c
tags: ["shell argument substitution", "shlex quoting", "regression prevention", "quick-command args", "discovery"]
timestamp: 2026-09-24T07:25:10.224286+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 7
confidence: 1
---
# Summary

The user inspected the implementation of the quick-command argument substitution fix. The diff confirms that `cli.py` now correctly integrates the new `substitute_quick_command_args` utility to expand user arguments before shell execution, addressing a regression where arguments were being lost.

## Facts
- A regression was identified where an upstream refactor dropped $1/$@ argument substitution in quick commands.
- The fix involves centralizing substitution logic in `hermes_cli/quick_command_args.py` to prevent future regressions.
- `cli.py` has been updated to call `substitute_quick_command_args` before shell execution.
- The substitution handles both `$1` (single quoted argument) and `$@` (split words) using `shlex`.
- Three dispatch paths must use this utility: `cli.py`, `gateway/run_inbound.py`, and `tui_gateway/methods_tools.py`.

## Concepts
- shell argument substitution
- shlex quoting
- regression prevention
- quick-command args

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/quick_command_args.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_quick_command_args.py`

_Importance: 7 · Confidence: 1_
