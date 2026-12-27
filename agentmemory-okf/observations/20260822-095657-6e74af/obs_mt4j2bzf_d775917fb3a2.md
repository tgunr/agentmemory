---
type: file_edit
title: Fix $@ placeholder expansion in quick command template substitution
description: Patch to /Users/davec/.hermes/hermes-agent/cli.py so $1 is one argument and $@ expands to separate words
resource: agentmemory://observation/obs_mt4j2bzf_d775917fb3a2
tags: ["shell placeholder substitution", "shlex quoting and splitting", "quick_commands config", "exec_cmd expansion", "CLI argument handling", "file_edit"]
timestamp: 2026-08-22T15:23:04.103827+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 6
confidence: 1
---
# Summary

The patch distinguishes between a whole-prompt placeholder and a word-list placeholder when expanding user arguments into quick command templates. This prevents subcommand-style scripts from receiving the entire prompt as a single argument where $@ was expected.

## Facts
- Modified exec_cmd placeholder replacement in cli.py around line 12344 within quick command execution logic.
- Added quoted_all built by joining shlex.quote(w) for each w in shlex.split(user_args), splitting user args into individual words.
- "$@" and '$@' now expand to quoted_all (word-separated), while "$1" and '$1' still expand to the full prompt as one argument.
- Bare fallback replacements for $1 and $@ also updated: $1 uses full shlex.quote(user_args), $@ uses quoted_all.
- Lint status reported ok; tool warned the file was last read with offset/limit pagination, so a full re-read is needed before overwriting.
- shell=True remains intentional because quick_commands are user-defined shell snippets from config.yaml, not agent/LLM controlled.

## Concepts
- shell placeholder substitution
- shlex quoting and splitting
- quick_commands config
- exec_cmd expansion
- CLI argument handling

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 6 · Confidence: 1_
