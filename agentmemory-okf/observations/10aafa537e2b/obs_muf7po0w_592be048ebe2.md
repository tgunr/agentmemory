---
type: FileRead
title: Read git pre-commit hook
description: Inspecting git hooks for hermes-agent module
resource: agentmemory://observation/obs_muf7po0w_592be048ebe2
tags: ["git hooks", "pre-commit hook", "git upstream tracking", "bash scripting", "fileread"]
timestamp: 2026-09-24T07:30:27.674653+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

The agent read the pre-commit hook located in the hermes-agent git module. This hook enforces a specific upstream tracking policy, likely to prevent accidental pushes to the origin repository.

## Facts
- The pre-commit hook prevents commits on branches tracking 'origin'.
- The script requires branches to track 'tg/*' instead of 'origin/*'.
- It uses git symbolic-ref and git rev-parse to check upstream status.

## Concepts
- git hooks
- pre-commit hook
- git upstream tracking
- bash scripting

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/pre-commit`

_Importance: 5 · Confidence: 1_
