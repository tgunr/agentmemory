---
type: CommandRun
title: Configured git alias tgpush for force-with-lease push
description: Set in ~/.hermes/hermes-agent repository
resource: agentmemory://observation/obs_mt5igk6l_23dde99e0d95
tags: ["git alias", "force-with-lease", "git push", "commandrun"]
timestamp: 2026-08-23T07:53:54.473253+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 4
confidence: 1
---
# Summary

The agent set a local git alias named tgpush in the hermes-agent repository to push the local tg-main branch to remote tg's main branch using --force-with-lease. The alias was successfully created and confirmed by reading it back, completing without errors.

## Facts
- Git alias "tgpush" configured as "push --force-with-lease tg tg-main:main"
- Command executed in directory ~/.hermes/hermes-agent
- Alias verified via git config --get alias.tgpush, returned configured value
- Exit code 0, no error

## Concepts
- git alias
- force-with-lease
- git push

## Files
- `~/.hermes/hermes-agent/.git/config`

_Importance: 4 · Confidence: 1_
