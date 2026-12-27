---
type: CommandRun
title: Verify $1 substitution quoted forms
description: Python shlex.quote replacement test
resource: agentmemory://observation/obs_mt4irvhp_8fe81b88da4e
tags: ["shell quoting", "shlex.quote", "command substitution", "positional parameters", "commandrun"]
timestamp: 2026-08-22T15:14:56.171386+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The test exercised a helper that replaces $1 and $@ in quoted and unquoted forms using shlex.quote. It confirms a single quoted argument is safely shell-quoted, while unrelated positional placeholders remain unchanged.

## Facts
- Ran a Python test in ~/.hermes/hermes-agent using venv/bin/python.
- sub('python3 x.py "$1"', "it's a test") returned python3 x.py 'it'"'"'s a test'.
- sub('python3 x.py $1 $2 $3', 'a b c') returned python3 x.py 'a b c' $2 $3, leaving $2 and $3 unsubstituted.
- Command exited with code 0.

## Concepts
- shell quoting
- shlex.quote
- command substitution
- positional parameters

_Importance: 4 · Confidence: 1_
