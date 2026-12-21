---
type: CommandRun
title: Fix /optimize slash command argument passing in Hermes
description: Session 20260822_064529_ad7c65 - exec_cmd $1/$@ placeholder substitution
resource: agentmemory://observation/obs_mt4o2m8z_ba48682a30c5
tags: ["Hermes slash command dispatch", "exec_cmd placeholder substitution ($1/$@)", "shlex.quote shell escaping", "commandrun"]
timestamp: 2026-08-22T17:43:15.485512+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 6
confidence: 1
---
# Summary

A session_search retrieved a conversation diagnosing why the Hermes /optimize slash command received an empty prompt. The dispatch layer ran exec_cmd verbatim through create_subprocess_shell without substituting the $1/$@ placeholder with the user's actual arguments, so $1 expanded to nothing. The fix substitutes shell-quoted args before execution in gateway/run.py, cli.py, and tui_gateway/methods_tools.py, resolving the empty-argument bug across multiple slash commands.

## Facts
- Tool session_search returned truncated conversation (171 messages, window 25) about fixing /optimize error on Hermes update warnings
- The /optimize command invokes python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1" via quick_commands in ~/.hermes/config.yaml
- Root cause: gateway/run.py:17726-17752 runs exec_cmd verbatim through create_subprocess_shell; $1 expands to nothing because no positional args are passed to the shell
- Same bug exists in cli.py and tui_gateway/methods_tools.py:451 command.dispatch method
- Fix: substitute $1/$@ placeholders in exec_cmd with user args shell-quoted via shlex.quote before running
- Fix applies to /optimize, /route, /classify, and /action slash commands simultaneously

## Concepts
- Hermes slash command dispatch
- exec_cmd placeholder substitution ($1/$@)
- shlex.quote shell escaping

## Files
- `gateway/run.py`
- `cli.py`
- `tui_gateway/methods_tools.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
