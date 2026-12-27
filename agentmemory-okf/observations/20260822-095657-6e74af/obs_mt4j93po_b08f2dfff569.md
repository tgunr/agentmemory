---
type: file_edit
title: Fixed $1/$@ shell argument expansion in slash command dispatch
description: SKILL.md patch separated quoted vs bare replacement logic
resource: agentmemory://observation/obs_mt4j93po_b08f2dfff569
tags: ["shell argument expansion", "shlex quoting", "$1 vs $@ substitution", "slash command dispatch", "分离 $1 与 $@ 的 shell 参数展开", "file_edit"]
timestamp: 2026-08-22T15:28:19.975789+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A patch updated SKILL.md to fix how shell command templates substitute $1 and $@. The original code used a single shlex.quote(user_args) for both placeholders, which broke subcommand-style slash commands because $@ received the entire prompt as one quoted string instead of individual words. The fix separates the two: $1 gets the whole prompt quoted as one argument, while $@ gets each word quoted separately so argparse receives proper argv entries like search, my, query.

## Facts
- File modified: /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Changed Python code to use quoted_one = shlex.quote(user_args) for $1 and quoted_all = " ".join(shlex.quote(w) for w in shlex.split(user_args)) for $@
- $1 expands to whole prompt as ONE argument; $@ expands to EACH word as its own argument
- Bug: using shlex.quote(user_args) for $@ wrapped everything in one quoted string, breaking subcommand-style scripts like /am search ...
- argparse saw "search my query" as a single invalid choice instead of three separate argv entries
- Replacement order preserved: quoted forms replaced before bare $1/$@ fallback
- Warning: file was last read with pagination; full re-read recommended before overwriting

## Concepts
- shell argument expansion
- shlex quoting
- $1 vs $@ substitution
- slash command dispatch
- 分离 $1 与 $@ 的 shell 参数展开

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 5 · Confidence: 1_
