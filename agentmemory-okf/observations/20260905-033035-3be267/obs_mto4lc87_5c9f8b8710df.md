---
type: FileRead
title: CLI command dispatch with quick command execution and merge conflict
description: Reading cli.py lines 3240-3300 showing command routing logic
resource: agentmemory://observation/obs_mto4lc87_5c9f8b8710df
tags: ["CLI command dispatch", "quick commands", "shell execution", "merge conflict", "credential sanitization", "fileread"]
timestamp: 2026-09-05T08:33:20.164227+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

The observation shows command routing logic in the hermes-agent CLI where user commands are dispatched to quick commands, plugins, skill bundles, or skill commands. A Git merge conflict marker exists in the quick command fallback path, duplicating earlier logic. The code includes shell execution with $1/$@ placeholder substitution and explicit environment sanitization to prevent credential leakage.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/cli.py, offset 3240, limit 80
- Command dispatch checks quick_commands, plugin slash commands, skill bundles, and skill commands in sequence
- Merge conflict marker <<<<< HEAD present at line 3255 with duplicated quick command logic below
- Quick commands support $1 (whole prompt) and $@ (each word) placeholder substitution via shlex.quote
- shell=True is intentional for user-defined shell snippets from config.yaml
- Environment sanitization performed to prevent API key and credential leakage

## Concepts
- CLI command dispatch
- quick commands
- shell execution
- merge conflict
- credential sanitization

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
