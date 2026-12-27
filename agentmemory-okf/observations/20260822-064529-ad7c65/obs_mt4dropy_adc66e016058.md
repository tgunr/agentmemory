---
type: discovery
title: Bug in user_args extraction in process_command: slash mismatch
description: base_cmd retains leading '/' but cmd_original may not, causing over-skip in slicing
resource: agentmemory://observation/obs_mt4dropy_adc66e016058
tags: ["command parsing bug", "quick_commands", "string slicing mismatch", "discovery"]
timestamp: 2026-08-22T12:54:49.315386+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 6
confidence: 1
---
# Summary

A simulation of process_command revealed that user_args extraction uses cmd_original[len(base_cmd):], which assumes cmd_original and base_cmd share the same leading-slash prefix. When they don't, the slice skips the command name plus part of the arguments. The robust fix is to split on the first whitespace instead of slicing by command length.

## Facts
- command example: '/optimize hermes update show warnings, should i be concerned?'
- base_cmd = cmd_lower.split()[0] = '/optimize' (retains leading slash)
- quick_commands lookup uses base_cmd.lstrip('/') = 'optimize'
- buggy extraction: user_args = cmd_original[len(base_cmd):].strip() over-skips when cmd_original lacks leading slash
- fix: use cmd_original.split(None, 1)[1].strip() (or empty string if no space)

## Concepts
- command parsing bug
- quick_commands
- string slicing mismatch

_Importance: 6 · Confidence: 1_
