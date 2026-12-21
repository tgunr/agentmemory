---
type: CommandRun
title: Skill creation rejected: hermes-slash-command-dispatch description too long
description: skill_manage create action failed validation
resource: agentmemory://observation/obs_mt4i19hu_e31ff50b0a13
tags: ["slash command dispatch", "quick_commands exec substitution", "shlex.quote", "shell argument injection", "commandrun"]
timestamp: 2026-08-22T14:54:14.607088+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A skill_manage create call for "hermes-slash-command-dispatch" was rejected because its 216-character description violates the 60-character system-prompt limit. The skill documents how Hermes slash commands (/optimize, /classify, /route, etc.) fail when $1/$@ placeholders aren't substituted with user-typed args across three dispatch paths, and warns about the double-quote nesting pitfall with shlex.quote. The detail must be relocated into the skill body with a concise, trigger-first description.

## Facts
- Tool: skill_manage, action: create, skill name: hermes-slash-command-dispatch
- Error: Description is 216 chars — exceeds 60-char system-prompt budget; index truncates to 57 chars + '...'
- Skill covers three Hermes slash-command dispatch paths: gateway/run.py, cli.py, tui_gateway/methods_tools.py
- Core bug: $1/$@ in quick_commands exec strings not substituted with user args via shlex.quote
- Quote-nesting pitfall: naive replace("$1", shlex.quote(args)) breaks when config wraps $1 in double quotes
- Instruction: move detail into skill body, keep description one sentence ending with a period

## Concepts
- slash command dispatch
- quick_commands exec substitution
- shlex.quote
- shell argument injection

## Files
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
