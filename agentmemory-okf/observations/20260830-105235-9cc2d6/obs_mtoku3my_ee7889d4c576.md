---
type: file_edit
title: Quote-nesting fix for $1/$@ template substitution
description: tui_gateway/methods_tools.py command placeholder replacement
resource: agentmemory://observation/obs_mtoku3my_ee7889d4c576
tags: ["shell quoting", "command template substitution", "shlex", "shell injection prevention", "quote nesting fix", "file_edit"]
timestamp: 2026-09-05T16:08:02.766785+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 6
confidence: 1
---
# Summary

The patch hardens command template placeholder substitution in tui_gateway/methods_tools.py against shell injection. Previously, bare $1/$@ replacement left surrounding template quotes live around shlex-escaped payloads, allowing user prompts with quotes/backticks/@url:/newlines to shatter quoting and execute shell fragments. The fix replaces the whole quoted forms first (stripping template quotes while preserving shlex escaping), then falls back to bare placeholders.

## Facts
- File modified: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Replaced naive cmd.replace("$1", quoted_one).replace("$@", quoted_all) with quoted-form-first replacement
- Now replaces "$1", '$1', "$@", '$@' before bare $1/$@ as fallback
- Uses shlex.quote and shlex.split for argument escaping
- Fix prevents shell injection when user input contains quotes, backticks, @url:, or newlines
- Lint status: ok
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- shell quoting
- command template substitution
- shlex
- shell injection prevention
- quote nesting fix

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 6 · Confidence: 1_
