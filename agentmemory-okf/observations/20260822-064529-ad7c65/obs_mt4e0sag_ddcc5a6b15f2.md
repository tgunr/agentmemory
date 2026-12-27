---
type: CommandRun
title: Tested all quick_commands from config.yaml with sample prompt
description: Discovered multiple issues in quick_command definitions and substitution logic
resource: agentmemory://observation/obs_mt4e0sag_ddcc5a6b15f2
tags: ["quick_commands", "config validation", "shell quoting", "shlex.quote", "argument substitution", "commandrun"]
timestamp: 2026-08-22T13:01:53.844551+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 6
confidence: 1
---
# Summary

A test harness iterated over every quick_command in config.yaml, simulating cli.py's $1/$@ substitution and running each command. Most simple commands succeeded but revealed a quoting bug where shlex.quote wraps the argument in single quotes inside the template's existing double quotes. Multi-argument commands (session-merge, session-move, session-transfer) failed because they require specific positional args not provided by the generic test prompt. The `am` entry is malformed (a string instead of dict).

## Facts
- Command tested all quick_commands entries from /Users/davec/.hermes/config.yaml using a sample prompt "test prompt here"
- `am` entry is a string, not a dict — malformed config entry, skipped during test
- `action` succeeded (returncode 0) but created an action with empty description due to prompt being consumed as interactive input
- `classify` succeeded — classified prompt as "none" with confidence 0.00
- `optimize` succeeded — suggested kilocode/kilo-auto/efficient (tier 2, low cost)
- `route` succeeded — routed to kilocode/kilo-auto/efficient, 9 Ollama models available
- `session-merge` failed (rc 1) — requires target_session_id and source_session_id arguments
- `session-move` failed (rc 1) — requires target_profile and session_id arguments
- `session-transfer` failed (rc 1) — template uses $1 $2 $3 but only $1 is substituted; $2 and $3 remain literal
- Double-quoting bug: templates containing "$1" produce "'test prompt here'" (shlex.quote inside existing double quotes) for all commands

## Concepts
- quick_commands
- config validation
- shell quoting
- shlex.quote
- argument substitution

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
