---
type: discovery
title: Bug: $1 placeholder not substituted in dispatch commands
description: Reading dispatch.md documentation about quick_commands exec_cmd fix
resource: agentmemory://observation/obs_mur9hg5o_d8c71a8dcdaa
tags: ["shell command substitution", "shlex.quote", "quick_commands dispatch", "exec_cmd placeholder injection", "discovery"]
timestamp: 2026-10-02T17:53:17.577324+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 6
confidence: 1
---
# Summary

Read documentation describing a bug where $1/$@ placeholders in quick_commands exec_cmd strings are not replaced with the user's actual prompt, causing silently empty arguments. The fix requires both async and sync dispatch paths to substitute placeholders with shlex.quote(user_args) before shell execution to safely handle prompts with spaces, quotes, and metacharacters.

## Facts
- File read: /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md (lines 59-104)
- Bug: $1 in exec_cmd from config.yaml is a shell positional param that expands to nothing; user prompt from event.get_command_args()/cmd_original is never injected
- Affects both gateway/run.py (async, create_subprocess_shell) and cli.py (sync, subprocess.run(shell=True))
- Fix: substitute $1 and $@ with shlex.quote(user_args) before running exec_cmd, where user_args is stripped prompt text
- Affected slash commands: /optimize, /route, /classify, /action — any quick_commands entry using "$1" or "$@"
- Files patched: gateway/run.py and cli.py

## Concepts
- shell command substitution
- shlex.quote
- quick_commands dispatch
- exec_cmd placeholder injection

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md`
- `gateway/run.py`
- `cli.py`

_Importance: 6 · Confidence: 1_
