---
type: discovery
title: Hermes slash-command-dispatch skill: empty args bug and three dispatch paths
description: post_tool_call terminal exploration of ~/.hermes/skills/hermes-slash-command-dispatch
resource: agentmemory://observation/obs_mt4icl5m_a22af85e8e75
tags: ["shell command argument substitution $1/$@", "shlex.quote", "quick_commands dispatch paths", "quote-nesting pitfall", "discovery"]
timestamp: 2026-08-22T15:03:02.934988+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

Explored the hermes-slash-command-dispatch skill directory and read its SKILL.md. The skill documents that Hermes slash commands (/optimize, /classify, /route, /action, /am, custom quick_commands) fail with empty args because the dispatch layer passes $1/$@ verbatim to shell subprocesses without injecting user args. All three dispatch paths (gateway HTTP/WS, CLI, desktop WebSocket) must be patched with shlex.quote substitution, and quote nesting must be handled carefully.

## Facts
- Skill name: hermes-slash-command-dispatch, version 1.0.0, fixes Hermes slash commands that run but receive empty argv.
- Three dispatch paths execute quick_commands type: exec commands: gateway/run.py (create_subprocess_shell), cli.py (subprocess.run shell=True), tui_gateway/methods_tools.py (command.dispatch / _substitute_quick_command_args).
- Root bug: exec_cmd string passed verbatim; $1/$@ expand to nothing because no args are passed to the shell subprocess; user prompt from event.get_command_args() never injected.
- Fix: substitute $1/$@ with shlex.quote(user_args) before invoking the shell in all three paths.
- Quote-nesting pitfall: config.yaml often wraps $1 in quotes, so naive substitution can break quoting in production.
- Skill files: SKILL.md, references/dispatch-paths.md, references/quote-nesting-repro.md located at /Users/davec/.hermes/skills/hermes-slash-command-dispatch/.

## Concepts
- shell command argument substitution $1/$@
- shlex.quote
- quick_commands dispatch paths
- quote-nesting pitfall

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/dispatch-paths.md`
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/quote-nesting-repro.md`
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
