---
type: CommandRun
title: grep found shell argument substitution patterns in gateway/run.py
description: Searched for $1, $@, and shlex usage in hermes-agent gateway
resource: agentmemory://observation/obs_mt4f4f69_6e8a33f3e7f5
tags: ["shell argument substitution", "shlex.quote", "command injection prevention", "commandrun"]
timestamp: 2026-08-22T13:32:43.086091+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

A terminal grep searched gateway/run.py for shell argument substitution patterns. Results show the codebase uses shlex.quote to safely substitute $1 and $@ placeholders with user-provided arguments, preventing shell injection when constructing commands from user input.

## Facts
- Command: grep -n "\$1\|\$@\|shlex" gateway/run.py | head -10
- shlex imported at lines 37 and 9452; shlex.split at line 9458
- shlex.quote used at line 11563 to join command parts safely
- Lines 17913-17921 substitute $1 / $@ placeholders with user_args via shlex.quote
- Line 30925 references a finish script [ "$1" = "78" ] check that never matches

## Concepts
- shell argument substitution
- shlex.quote
- command injection prevention

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 5 · Confidence: 1_
