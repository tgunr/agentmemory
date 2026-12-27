---
type: CommandRun
title: Tested fm_router presence and shell argument substitution
description: Diagnostic command checked fm_router paths and a Python shlex-based $1/$@ substitution helper
resource: agentmemory://observation/obs_mto6iug5_63ffbbd080d7
tags: ["shell quoting", "shlex.quote", "shell argument substitution", "fm_router", "terminal command approval", "commandrun"]
timestamp: 2026-09-05T09:27:23.041968+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The check confirmed fm_router is installed in both expected locations, but the direct substitution test exposed a quoting bug in the helper. The helper wraps arguments with shlex.quote while the target command already uses double quotes, producing nested quoting, and does not substitute empty arguments. This makes generated classify commands malformed and likely unreliable.

## Facts
- fm_router exists at /Users/davec/.kilo/bin/fm_router and /Users/davec/.startup/.kilo/bin/fm_router; both are executable 138952-byte files dated Aug 11 07:17.
- The substitution helper produced extra quoting for $1, e.g. input fix the login bug in redmine yielded python3 classify.py "'fix the login bug in redmine'".
- For input containing an internal double quote, the generated command retained messy nested quoting rather than a safely quoted single argument.
- An empty argument returned the command unchanged with a literal $1 instead of substituting an empty value.
- The terminal command required user approval and was approved before execution.

## Concepts
- shell quoting
- shlex.quote
- shell argument substitution
- fm_router
- terminal command approval

## Files
- `/Users/davec/.kilo/bin/fm_router`
- `/Users/davec/.startup/.kilo/bin/fm_router`

_Importance: 4 · Confidence: 1_
