---
type: FileRead
title: Read pre-commit hook enforcing tg remote tracking
description: /Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-commit
resource: agentmemory://observation/obs_muf7fqdf_c46c14b47383
tags: ["git pre-commit hook", "branch upstream tracking policy", "tg vs origin remote enforcement", "fileread"]
timestamp: 2026-09-24T07:22:44.158274+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

Read a git pre-commit hook that blocks commits on any branch tracking origin/*. The hook enforces a workflow where branches must track the tg remote instead, suggesting tg/main as the upstream target. This is a workflow guardrail configured in the hermes-agent submodule.

## Facts
- File is a bash pre-commit git hook, 14 lines, 459 bytes
- Hook exits 0 if on a detached HEAD (no branch)
- Hook rejects commits when branch upstream matches origin/* pattern
- Error message instructs to switch to branch tracking tg/* or run git branch --set-upstream-to=tg/main
- Policy enforces that local branches track the tg remote, not origin

## Concepts
- git pre-commit hook
- branch upstream tracking policy
- tg vs origin remote enforcement

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-commit`

_Importance: 5 · Confidence: 1_
