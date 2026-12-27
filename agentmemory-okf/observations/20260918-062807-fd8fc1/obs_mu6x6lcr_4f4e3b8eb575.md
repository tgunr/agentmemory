---
type: file_edit
title: Add quick command argument substitution to cli.py
description: Patch to /Users/davec/.hermes/hermes-agent/cli.py around line 3300
resource: agentmemory://observation/obs_mu6x6lcr_4f4e3b8eb575
tags: ["quick command argument substitution", "shell placeholder $1 $@", "subprocess command execution", "file_edit"]
timestamp: 2026-09-18T12:13:32.183372+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

A patch to cli.py adds argument placeholder substitution for quick commands. Before executing a quick command via subprocess, $1 and $@ placeholders are now replaced with user-provided arguments so prompts are passed through correctly rather than expanding to empty strings in the shell.

## Facts
- Added import of substitute_quick_command_args from hermes_cli.quick_command_args
- Added exec_cmd = substitute_quick_command_args(exec_cmd, user_args) before subprocess execution
- Substitutes $1 / $@ placeholders so user args reach the script instead of expanding empty in shell
- Lint status ok; warning notes file was previously read with offset/limit pagination

## Concepts
- quick command argument substitution
- shell placeholder $1 $@
- subprocess command execution

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
