---
type: discovery
title: Hermes agent repo status: 68 commits ahead of tg/main
description: Ran git status, branch info, HEAD log, and hermes --version in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt5h2bhm_00a4da4f7f91
tags: ["git status", "branch ahead-behind", "version check", "discovery"]
timestamp: 2026-08-23T07:14:50.408641+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 2
confidence: 1
---
# Summary

Inspected the Hermes agent repository state to confirm synchronization with the remote tracking branch and verify the installed version. The local main branch is 68 commits ahead of tg/main with one commit behind, and the working tree is clean.

## Facts
- Branch main is ahead 68 and behind 1 relative to tg/main
- Working tree is clean (no modified/untracked files shown)
- Current HEAD: 1684877868 dated 2026-08-22 23:46:06 -0700, message: "fix(update): a gateway killed by the restart phase and never replaced now fails the fleet check (DOWN row)"
- Reported version: Hermes Agent v0.20.5 (2026.8.19), upstream 16848778
- Install directory: /Users/davec/.hermes/hermes-agent

## Concepts
- git status
- branch ahead-behind
- version check

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
