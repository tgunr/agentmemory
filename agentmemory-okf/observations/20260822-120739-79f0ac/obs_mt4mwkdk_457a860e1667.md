---
type: CommandRun
title: Unified slash commands across Hermes profiles
description: Committed ~/.hermes/config.yaml with profile-wide command sync and session path fixes
resource: agentmemory://observation/obs_mt4mwkdk_457a860e1667
tags: ["slash commands", "profile configuration", "git commit", "skill portability", "session migration paths", "commandrun"]
timestamp: 2026-08-22T17:10:33.508454+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 6
confidence: 1
---
# Summary

A terminal command staged and committed ~/.hermes/config.yaml to unify 12 slash commands across all profiles. It also corrected session-merge and session-move targets to the canonical hermes-workspace-context/session_move.py path while preserving each profile's existing non-quick_commands settings. The pre-commit portability check passed for 153 skills, and commit ba991d6 succeeded with 23 insertions and 17 deletions.

## Facts
- Commit ba991d6 on master: fix(quick_commands): unify all slash commands across profiles
- Only ~/.hermes/config.yaml changed, with 23 insertions and 17 deletions
- Unified 12 slash commands into every profile config: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, and llamacpp-swap
- Fixed session-merge and session-move targets from the missing ~/.hermes/session_move.py to the canonical hermes-workspace-context/session_move.py path
- Preserved each profile's existing non-quick_commands configuration
- Pre-commit skill portability check checked 153 skills, marked 2 as portable, and reported all portable skills as clean
- Command exited with code 0

## Concepts
- slash commands
- profile configuration
- git commit
- skill portability
- session migration paths

## Files
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
