---
type: FileRead
title: Read cli.py quick command exec logic
description: /Users/davec/.hermes/hermes-agent/cli.py lines 12328-12357
resource: agentmemory://observation/obs_mt4gs4ax_598f61990d5b
tags: ["quick command execution", "placeholder substitution", "shlex.quote", "CLI command dispatch", "subprocess安全", "fileread"]
timestamp: 2026-08-22T14:19:08.358018+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

Read a section of the Hermes agent CLI showing how user-defined quick commands are executed. The code extracts base_cmd, looks up matching quick commands, and substitutes $1/$@ placeholders with shlex.quote(user_args) before subprocess execution. This matters because it safely passes user arguments to exec commands while avoiding shell quoting pitfalls.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/cli.py
- Lines read: 12328-12357 (30 lines of 21469 total), file size 1000802 bytes
- Result truncated; next offset suggested: 12358
- Code checks quick_commands config; if type == "exec", runs command via subprocess
- User args substituted for $1/$@ placeholders using shlex.quote()
- Handles quoted forms: "$1", "$@", '$1', '$@', plus bare $1/$@ fallback
- Comment explains quoted forms prevent nested shlex.quote output issues

## Concepts
- quick command execution
- placeholder substitution
- shlex.quote
- CLI command dispatch
- subprocess安全

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
