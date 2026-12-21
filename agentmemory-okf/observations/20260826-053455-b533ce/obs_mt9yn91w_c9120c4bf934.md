---
type: Search
title: Quick command exec handling found in cli.py
description: Search results for quick_commands, exec type, and $1/$2 placeholders in Hermes CLI
resource: agentmemory://observation/obs_mt9yn91w_c9120c4bf934
tags: ["quick commands", "exec command execution", "$1 $@ placeholder substitution", "shlex.quote", "search"]
timestamp: 2026-08-26T10:38:05.201827+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

A file search located quick command execution logic in cli.py. The code reads quick_commands from config, displays them in the help output, and executes exec-type commands via subprocess with $1 (whole prompt) and $@ (per-word) placeholder substitution. Comments detail quoting behavior to prevent shell escaping issues.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/cli.py
- Pattern matched: quick_commands|type: exec|command_allowlist|\\$1|\\$2
- Lines 9422-9429 display configured quick commands from config
- Lines 12535-12556 handle exec-type quick commands with subprocess
- $1 substitutes whole prompt as one argument; $@ substitutes each word separately
- Comment explains quoted $1 handling avoids nested single-quote issues with shlex.quote()
- Total matches: 64, output truncated

## Concepts
- quick commands
- exec command execution
- $1 $@ placeholder substitution
- shlex.quote

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
