---
type: file_edit
title: Added quoted placeholder substitution for $1/$@ in cli.py
description: Patch to /Users/davec/.hermes/hermes-agent/cli.py
resource: agentmemory://observation/obs_mt4e2tf2_e4e4f7f34185
tags: ["shell variable substitution", "shlex.quote", "placeholder replacement", "file_edit"]
timestamp: 2026-08-22T13:03:28.618901+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A patch was applied to cli.py to improve placeholder substitution logic. Previously only bare $1 and $@ were replaced with user arguments. Now quoted variants ("$1", "$@", '$1', '$@') are handled first, preventing shlex.quote() output from being nested inside config quotes where single quotes would become literal. This ensures user prompts reach the script correctly regardless of how the config wraps placeholders.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/cli.py at line ~12337
- Added replacement of quoted forms "$1", "$@", '$1', '$@' before bare $1/$@ fallback
- Uses shlex.quote(user_args) to safely substitute user arguments into exec_cmd
- Comment explains quoted forms are replaced entirely to avoid nesting single-quoted shlex output inside double quotes
- Lint status: ok, patch applied successfully

## Concepts
- shell variable substitution
- shlex.quote
- placeholder replacement

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
