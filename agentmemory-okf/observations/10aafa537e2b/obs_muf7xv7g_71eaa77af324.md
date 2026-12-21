---
type: CommandRun
title: Diff adds quick-command arg expansion and provider usage fields
description: git diff of cli.py, gateway/run_inbound.py, tui_gateway/contracts/common.py, and tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_muf7xv7g_71eaa77af324
tags: ["quick command argument substitution", "TUI gateway", "provider usage metadata", "function-local imports", "subprocess timeout handling", "sanitized subprocess environment", "commandrun"]
timestamp: 2026-09-24T07:36:50.232621+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 7
confidence: 1
---
# Summary

A git diff showed patches restoring quick-command argument expansion across CLI, gateway, and TUI execution paths and adding provider usage fields to TUI contracts. The changes also address a TUI slash-worker NameError by using function-local imports and increase the quick-command subprocess timeout. These edits prevent lost $1/$@ arguments and keep provider credit/usage readouts scoped to matching paid providers.

## Facts
- cli.py quick-command exec now imports substitute_quick_command_args from hermes_cli.quick_command_args and expands $1/$@ from user_args before shell execution; the comment calls this a regression lock for a 2026-09-18 upstream refactor that silently dropped substitution.
- gateway/run_inbound.py applies the same substitution for exec quick commands using (event.get_command_args() or "").strip() before calling _hm_run_exec_quick_command.
- tui_gateway/methods_tools.py adds a function-local import and substitution in _dispatch_quick for type exec, then runs subprocess.run with shell=True, a sanitized build_subprocess_env() environment, and _capture_run_kwargs(120); it now handles subprocess.TimeoutExpired by returning _err(rid, 4019, ... timed out after 120s (cold model load?) ...).
- The methods_tools diff comments that the handler is re-bound into server.py globals by the slash worker, where a module-level import would be absent and cause NameError; a local import resolves via sys.modules at call time.
- tui_gateway/contracts/common.py adds optional provider_usage and provider_usage_url fields to Usage; comments describe a paid-provider balance readout such as Kilo credits and Pass, attached by tui_gateway/server.py::_get_usage from the cron collector feed scripts/kilo_usage_status.json when the session provider matches, and omitted for free or local-model sessions.
- The terminal diff output was truncated after the methods_tools.py timeout-handling excerpt.

## Concepts
- quick command argument substitution
- TUI gateway
- provider usage metadata
- function-local imports
- subprocess timeout handling
- sanitized subprocess environment

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/common.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 7 · Confidence: 1_
