---
type: file_edit
title: Add quoted $1/$@ substitution support to _substitute_quick_command_args
description: Patch applied to methods_tools.py to handle config-wrapped shell variables
resource: agentmemory://observation/obs_mt4e33gt_d43fe884aa3e
tags: ["shell argument substitution", "shlex.quote", "quick commands", "file_edit"]
timestamp: 2026-08-22T13:03:41.643164+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A patch was applied to methods_tools.py updating the _substitute_quick_command_args function. The function now replaces quoted forms of $1 and $@ (with surrounding double or single quotes) before falling back to bare replacement, ensuring shell-quoted arguments from shlex.quote() are not incorrectly nested inside config-provided quotes where single quotes would be treated literally.

## Facts
- Modified function _substitute_quick_command_args in /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Added replacement of quoted forms "$1", "$@", '$1', '$@' before bare $1/$@ replacement
- Uses shlex.quote(arg) to shell-quote the argument
- Fix prevents single-quoted shlex.quote() output from being nested inside double quotes where single quotes become literal
- Lint status: ok, no errors

## Concepts
- shell argument substitution
- shlex.quote
- quick commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
