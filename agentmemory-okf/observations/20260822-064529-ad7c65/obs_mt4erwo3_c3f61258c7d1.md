---
type: discovery
title: Bug: command template quote nesting in cli.py config command
description: Shell argument quoting breaks when substituting user args into template
resource: agentmemory://observation/obs_mt4erwo3_c3f61258c7d1
tags: ["shell quoting", "shlex.quote", "command template substitution", "argument parsing", "discovery"]
timestamp: 2026-08-22T13:22:59.230672+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 6
confidence: 1
---
# Summary

A diagnostic simulation reproduced a quoting bug in cli.py's config command handling. Because the template wraps \$1 in double quotes and the substitution only replaces the placeholder, shlex.quote's output (single-quoted) ends up nested inside double quotes, making the quotes literal. The correct approach replaces the whole quoted placeholder "\$1" with the shlex-quoted value.

## Facts
- Command template is: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "\$1"
- Current code replaces \$1 with shlex.quote(user_args), producing nested quotes: "'...'" inside double quotes
- Nested single quotes inside double quotes are treated as literal characters by the shell
- Result: optimize.py receives argv[1] including literal single quotes around the user string
- Fix: replace the entire "\$1" (including surrounding double quotes) with shlex.quote(user_args)
- Fixed command yields correct argv[1] = user_args without extra quotes

## Concepts
- shell quoting
- shlex.quote
- command template substitution
- argument parsing

## Files
- `cli.py`

_Importance: 6 · Confidence: 1_
