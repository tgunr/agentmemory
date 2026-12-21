---
type: file_write
title: Quote-nesting bug documented for Hermes quick_commands dispatch
description: references/quote-nesting-repro.md written to hermes-slash-command-dispatch skill
resource: agentmemory://observation/obs_mt4i802q_fb8be0d97d9c
tags: ["shell quoting", "shlex.quote", "Hermes quick_commands", "POSIX shell quoting", "file_write"]
timestamp: 2026-08-22T14:59:28.991462+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A reference markdown file was written documenting a quote-nesting bug in Hermes slash command dispatch. When quick_commands config wraps $1 in double quotes and dispatch naively substitutes shlex.quote() output, single quotes become literal characters inside shell double quotes, corrupting arguments. The document prescribes replacing the most specific quoted form first (double-quoted, then single-quoted, then bare) to handle all three config styles correctly.

## Facts
- File references/quote-nesting-repro.md written via skill_manage write_file action
- Skill: hermes-slash-command-dispatch; full path /Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/quote-nesting-repro.md
- Bug: naive exec_cmd.replace("$1", shlex.quote(user_args)) produces nested quotes when config wraps $1 in double quotes
- shlex.quote("hello world") returns 'hello world'; inserting into '"$1"' yields "'hello world'" inside double quotes where single quotes are literal
- Correct fix replaces '"$1"' first, then "'$1'", then bare '$1' to avoid clobbering quoted forms
- POSIX shell spec: single quotes are literal inside double quotes; everything is literal inside single quotes

## Concepts
- shell quoting
- shlex.quote
- Hermes quick_commands
- POSIX shell quoting

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/quote-nesting-repro.md`

_Importance: 5 · Confidence: 1_
