---
type: file_write
title: Repro script for zsh alias jo vs function jo conflict
description: Diagnostic script written to /tmp/hermes-verify-aj/repro.sh to isolate zsh alias/function definition behavior
resource: agentmemory://observation/obs_muuv7kw7_6bbb730eb4c2
tags: ["zsh aliases", "alias expansion", "function definition", "shell repro script", "setopt aliases", "zsh -f", "file_write"]
timestamp: 2026-10-05T06:24:47.236233+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 2
confidence: 1
---
# Summary

A diagnostic script was written to reproduce a conflict between a zsh alias named jo and a function definition named jo under setopt aliases. The script compares behavior with aliases enabled and disabled, plus a fix shape using the function keyword.

## Facts
- Wrote 786 bytes to /tmp/hermes-verify-aj/repro.sh; verified true, lint skipped (no linter for .sh files).
- Script creates /tmp/hermes-verify-aj/repro.zsh containing setopt aliases, an alias jo='HERMES_HOME=~/jo hermes', and a function jo() { print "jo body" }.
- First test runs /bin/zsh -f -c "source $T/repro.zsh" with aliases enabled; second control runs the same with unsetopt aliases and expects no output.
- Additional controls test aliases on without an alias named jo, and a fix shape using 'function jo { ... }' in repro2.zsh.

## Concepts
- zsh aliases
- alias expansion
- function definition
- shell repro script
- setopt aliases
- zsh -f

## Files
- `/tmp/hermes-verify-aj/repro.sh`

_Importance: 2 · Confidence: 1_
