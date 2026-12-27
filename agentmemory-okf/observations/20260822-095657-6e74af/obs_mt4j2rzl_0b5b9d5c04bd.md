---
type: file_edit
title: Updated quick command argument substitution for $1 and $@
description: Patch in methods_tools.py changed how shell-quoted arguments are expanded.
resource: agentmemory://observation/obs_mt4j2rzl_0b5b9d5c04bd
tags: ["shell argument substitution", "shlex.quote and shlex.split", "quick command configuration", "Python helper refactor", "file_edit"]
timestamp: 2026-08-22T15:23:24.846625+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

The edit updated quick command argument expansion so $1 and $@ behave differently: $1 receives the full arg as one shell-quoted argument, while $@ splits the arg into words and quotes each. This fixes cases where quoted placeholders in config could receive nested quotes that shlex.quote would otherwise make literal.

## Facts
- Modified /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py in _substitute_quick_command_args.
- New code computes quoted_one with shlex.quote(arg) and quoted_all by splitting arg with shlex.split and quoting each word joined by spaces.
- $1 substitutes the whole arg as one argument; $@ substitutes each word as its own argument for subcommand-style scripts.
- Replacement still handles quoted forms "$1"/"$@" and '$1'/'$@' before bare placeholders, avoiding nesting of single-quoted shlex.quote output inside double quotes.
- Function still returns cmd unchanged when arg is empty.
- Patch reported success with lint status ok; tool warned the file was last read with partial pagination.

## Concepts
- shell argument substitution
- shlex.quote and shlex.split
- quick command configuration
- Python helper refactor

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
