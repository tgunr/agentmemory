---
type: discovery
title: Git hooks enforce push/commit only to 'tg' remote, not 'origin'
description: Active pre-push and pre-commit hooks in hermes-agent submodule
resource: agentmemory://observation/obs_munxwcip_d5ef0b68e47f
tags: ["git hooks", "remote enforcement", "pre-push hook", "pre-commit hook", "discovery"]
timestamp: 2026-09-30T10:05:38.782690+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The repository uses git hooks to enforce that all commits and pushes target the 'tg' remote rather than 'origin'. The pre-commit hook validates branch upstream tracking, while the pre-push hook blocks origin pushes outright.

## Facts
- Pre-push hook blocks pushes where remote_name is "origin", directing use of 'git push tg'
- Pre-commit hook blocks commits on branches whose upstream is origin/*, requiring tg/* tracking
- Active hooks present: pre-commit and pre-push
- Hooks located at /Users/davec/.hermes/.git/modules/hermes-agent/hooks

## Concepts
- git hooks
- remote enforcement
- pre-push hook
- pre-commit hook

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-commit`
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-push`

_Importance: 5 · Confidence: 1_
