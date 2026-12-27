---
type: CommandRun
title: Configure Git main to rebase pulls with autoStash
description: Run in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munyikrq_320b31adbb1c
tags: ["Git configuration", "branch rebase", "rebase.autoStash", "git pull fetch and rebase behavior", "merge ref", "commandrun"]
timestamp: 2026-09-30T10:22:55.907524+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Configured the local Git repository so pulls on main use rebase and preserve stashed changes during rebase. The settings were verified successfully, and branch.main.merge is refs/heads/main. This should avoid merge commits on future main pulls while keeping rebase workflows safer with local changes.

## Facts
- Set branch.main.rebase to true in the repository at /Users/davec/.hermes/hermes-agent.
- Set rebase.autoStash to true.
- Verification returned true for both branch.main.rebase and rebase.autoStash with exit code 0.
- Checking branch.main.merge returned refs/heads/main.

## Concepts
- Git configuration
- branch rebase
- rebase.autoStash
- git pull fetch and rebase behavior
- merge ref

## Files
- `/Users/davec/.hermes/hermes-agent/.git/config`

_Importance: 5 · Confidence: 1_
