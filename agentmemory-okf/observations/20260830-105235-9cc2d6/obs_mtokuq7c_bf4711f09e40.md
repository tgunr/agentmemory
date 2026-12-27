---
type: file_write
title: Wrote verification script for shell argument substitution
description: Post-tool-call observation from write_file hook
resource: agentmemory://observation/obs_mtokuq7c_bf4711f09e40
tags: ["shell argument substitution", "shlex tokenization", "placeholder expansion ($1, $@)", "file_write"]
timestamp: 2026-09-05T16:08:32.031317+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Created a verification script at /tmp/hermes-verify-subst.py to test the _substitute_quick_command_args helper function. The script validates that shell argument placeholders ($1 and $@) are correctly substituted into command templates while preserving prompt integrity, using shlex.split to confirm proper tokenization. This matters because it guards against shell injection and argument-splitting bugs when user prompts are embedded into command-line invocations.

## Facts
- Wrote 2102-byte Python script to /tmp/hermes-verify-subst.py (resolved to /private/tmp/hermes-verify-subst.py)
- Script loads and tests _substitute_quick_command_args from /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Tests $1 substitution with double-quoted, single-quoted, and bare config forms against a hostile prompt containing quotes, backticks, and $ signs
- Uses shlex.split to verify the substituted command tokenizes into exactly 3 tokens with the prompt intact
- Tests $@ form expansion producing individual word tokens
- Write operation verified: dirs_created=true, lint status ok, no errors

## Concepts
- shell argument substitution
- shlex tokenization
- placeholder expansion ($1, $@)

## Files
- `/tmp/hermes-verify-subst.py`
- `/private/tmp/hermes-verify-subst.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
