---
type: CommandRun
title: Commit documents $1 vs $@ substitution distinction in slash-command-dispatch
description: git commit in ~/.hermes adding skills/hermes-slash-command-dispatch/SKILL.md
resource: agentmemory://observation/obs_mt4j97rg_f8da4e60b4c2
tags: ["shell argument substitution ($1 vs $@)", "shlex.quote", "slash command dispatch", "git commit", "commandrun"]
timestamp: 2026-08-22T15:28:25.225374+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

A terminal command committed a new skill doc in ~/.hermes explaining the $1 vs $@ substitution distinction for slash command dispatch. The commit notes that applying shlex.quote() to both broke subcommand-style scripts such as /am search <query>. A portable skills validation also ran, confirming all 2 portable skills among 153 checked are clean.

## Facts
- Commit 4453db1 on master: docs(skills): document $1 vs $@ substitution distinction in slash-command-dispatch
- 1 file changed, 194 insertions, new file mode 100644: skills/hermes-slash-command-dispatch/SKILL.md
- Pre-commit check: 153 skills checked, 2 marked portable, all portable skills clean
- $1 passes the whole prompt as ONE argument; $@ passes each word as its own argument
- Old shlex.quote() guidance for both broke subcommand-style scripts like /am search <query>

## Concepts
- shell argument substitution ($1 vs $@)
- shlex.quote
- slash command dispatch
- git commit

## Files
- `skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 5 · Confidence: 1_
