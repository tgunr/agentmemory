---
type: file_edit
title: Improved $1/$@ placeholder substitution in run.py
description: gateway/run.py placeholder replacement logic enhanced
resource: agentmemory://observation/obs_mt4h5pdy_8e2356a3a7d1
tags: ["shell argument substitution", "shlex.quote", "placeholder replacement", "config placeholder quoting", "file_edit"]
timestamp: 2026-08-22T14:29:42.209968+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A patch to /Users/davec/.hermes/hermes-agent/gateway/run.py upgraded the $1/$@ placeholder substitution logic to handle quoted wrapper forms before falling back to bare placeholders, ensuring user command arguments are safely shell-escaped via shlex.quote() without being corrupted by existing config quotes.

## Facts
- Modified file: /Users/davec/.hermes/hermes-agent/gateway/run.py around line 17912
- Old code replaced bare $1 and $@ with shlex.quote(user_args) directly
- New code first replaces quoted forms ("$1", '"$@", "'$1'", "'$@'") then falls back to bare $1/$@
- Purpose: prevent shlex.quote() output from being nested inside config quotes where single quotes become literal
- Patch applied via replace mode; lint status ok
- Warning: file was last read with pagination; full re-read recommended before overwriting

## Concepts
- shell argument substitution
- shlex.quote
- placeholder replacement
- config placeholder quoting

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
