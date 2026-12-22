---
type: task
title: Memory updated: git convention changed from local branch to main
description: Post-tool-call memory write for ~/.hermes/hermes-agent workflow
resource: agentmemory://observation/obs_munwzv9c_5c745e9e63ec
tags: ["git workflow", "branch management", "agent memory", "~/.hermes/hermes-agent", "task"]
timestamp: 2026-09-30T09:40:23.421628+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The agent's persistent memory was updated to change the git workflow convention for ~/.hermes/hermes-agent from committing to the `local` branch to committing directly to `main` (which tracks tg/main). The stale `local` branch from September 2026 is retired, with all its unique commits already present in main. The memory write completed successfully at 98% capacity usage.

## Facts
- Git work in ~/.hermes/hermes-agent now targets `main` (tracks tg/main); commit directly to main, never create new branches for routine commits
- The old `local` branch (stale personal fork from Sept 2026) is retired; none of its unique commits are missing from main
- Memory replacement succeeded: usage 98% (1,348/1,375 chars), entry count 4
- Replaced previous entry that instructed committing to the branch literally named `local`

## Concepts
- git workflow
- branch management
- agent memory
- ~/.hermes/hermes-agent

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
