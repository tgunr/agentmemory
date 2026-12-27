---
type: CommandRun
title: zsh probe script fails with bad substitution at line 12
description: /tmp/hermes-verify-aj/probe.sh run in interactive zsh
resource: agentmemory://observation/obs_muuv2zsr_45bfff483a12
tags: ["shell script debugging", "zsh bad substitution error", "parameter expansion / command substitution", "commandrun"]
timestamp: 2026-10-05T06:21:13.272612+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

A zsh probe script at /tmp/hermes-verify-aj/probe.sh was executed in an rc-loaded interactive zsh shell. It failed at line 12 with a "bad substitution" error, indicating a shell syntax issue with parameter or command expansion. The pipeline through head -40 resulted in exit code 0 despite the script error.

## Facts
- Script /tmp/hermes-verify-aj/probe.sh executed via /bin/zsh
- Failure at line 12: "bad substitution" error
- Output header: "=== in rc-loaded interactive zsh ==="
- Command piped through head -40; reported exit_code 0

## Concepts
- shell script debugging
- zsh bad substitution error
- parameter expansion / command substitution

## Files
- `/tmp/hermes-verify-aj/probe.sh`

_Importance: 3 · Confidence: 1_
