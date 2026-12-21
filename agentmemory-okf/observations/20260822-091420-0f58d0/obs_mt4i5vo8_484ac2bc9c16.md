---
type: subagent
title: Create Hermes slash-command-dispatch skill for empty-args bug
description: skill_manage action=create
resource: agentmemory://observation/obs_mt4i5vo8_484ac2bc9c16
tags: ["shlex.quote shell argument substitution", "Hermes quick_commands exec dispatch", "slash command argument passing", "quote-nesting pitfall", "subagent"]
timestamp: 2026-08-22T14:57:49.972574+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool created a Hermes skill documenting a fix for slash commands that run but receive empty arguments. All three Hermes exec dispatch paths (gateway, CLI, desktop TUI WebSocket) must substitute $1/$@ with shlex.quote(user_args), and a quote-nesting pitfall is documented where double-quoted "$1" in config.yaml breaks naive substitution. Two advisory lint warnings note missing reference files.

## Facts
- Created skill hermes-slash-command-dispatch v1.0.0 by Hermes Agent, MIT license, platforms macos/linux
- Skill file at /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Fixes slash commands (/optimize, /classify, /route, /action, /am) receiving empty argv or literal quote characters
- Three dispatch paths require patching: gateway/run.py (create_subprocess_shell), cli.py (subprocess.run shell=True), tui_gateway/methods_tools.py (command.dispatch)
- Fix: substitute $1/$@ with shlex.quote(user_args) before executing exec commands
- Quote-nesting pitfall: config wraps "$1" in double quotes; naive replace leaves quoted output inside double quotes
- Lint warnings: missing references/dispatch-paths.md and references/quote-nesting-repro.md (advisory, not blockers)

## Concepts
- shlex.quote shell argument substitution
- Hermes quick_commands exec dispatch
- slash command argument passing
- quote-nesting pitfall

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 5 · Confidence: 1_
