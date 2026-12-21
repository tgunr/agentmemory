---
type: CommandRun
title: Skill command check aborted by hermes_constants import error
description: Attempted to verify slash commands under HERMES_PROFILE=develop before discovering a Python runtime incompatibility
resource: agentmemory://observation/obs_mt4i8byg_c56d31c0eedd
tags: ["HERMES_PROFILE", "scan_skill_commands", "hermes_constants", "Python PEP 604 union type", "ContextVar annotation", "terminal exit code masking by pipe", "commandrun"]
timestamp: 2026-08-22T14:59:44.390204+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

A diagnostic terminal command tried to enumerate Hermes skill commands for the develop profile by importing hermes_constants and scan_skill_commands. It aborted during the hermes_constants import because of a Python runtime incompatibility in a ContextVar annotation, so the slash-command checks never ran. Rerun without piping through tail and with a compatible Python interpreter to obtain the real exit code and command results.

## Facts
- Command was run from ~/.hermes/hermes-agent with HERMES_HOME=~/.hermes/profiles/develop and HERMES_PROFILE=develop.
- It imported hermes_constants.get_hermes_home and agent.skill_commands.scan_skill_commands, then checked whether /route, /classify, /optimize, and /action were found.
- The import failed at /Users/davec/.hermes/hermes-agent/hermes_constants.py line 17 with TypeError: unsupported operand type(s) for |: 'type' and 'type'.
- The failure indicates the active Python interpreter does not support the PEP 604 union annotation str | object at runtime, likely requiring Python 3.10+ or future annotations.
- No skill command availability was determined because the script stopped before scan_skill_commands results were printed.
- The reported exit_code 0 came from the trailing tail -20 pipeline, not the original command, so the true status remains unknown until rerun without a pipe.

## Concepts
- HERMES_PROFILE
- scan_skill_commands
- hermes_constants
- Python PEP 604 union type
- ContextVar annotation
- terminal exit code masking by pipe

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 3 · Confidence: 1_
