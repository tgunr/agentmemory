---
type: discovery
title: Hermes slash-command dispatch skill viewed
description: Fix for slash commands that run but receive empty args
resource: agentmemory://observation/obs_mtbcjxpe_7de6b1f24869
tags: ["hermes slash command dispatch", "quick_commands exec alias", "shell positional parameter substitution", "shlex quoting", "discovery"]
timestamp: 2026-08-27T09:55:11.328091+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 7
confidence: 1
---
# Summary

The skill documents root causes and fixes for Hermes slash commands that execute but receive empty arguments. The most common root cause is an invalid type: slash config entry; other causes include missing quick_commands in a profile's config and unpatched dispatch paths that fail to substitute $1/$@ with the user's typed args.

## Facts
- quick_commands entries only accept type: exec or type: alias; type: slash is invalid and falls through to unsupported-type errors
- Each profile has its own config.yaml; quick_commands must be defined in every profile that should have them
- Three dispatch paths must all be patched: gateway/run.py, cli.py, and tui_gateway/methods_tools.py
- Bug: exec_cmd string is passed verbatim to shell subprocess, so $1/$@ expand to nothing because user args are never injected
- Gateway path uses asyncio.create_subprocess_shell near quick_commands in ~/.hermes/hermes-agent/gateway/run.py

## Concepts
- hermes slash command dispatch
- quick_commands exec alias
- shell positional parameter substitution
- shlex quoting

## Files
- `~/.hermes/hermes-agent/gateway/run.py`
- `~/.hermes/hermes-agent/cli.py`
- `~/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 7 · Confidence: 1_
