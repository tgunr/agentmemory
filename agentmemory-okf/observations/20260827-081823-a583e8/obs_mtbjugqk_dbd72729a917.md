---
type: CommandRun
title: Git state inspection of hermes-agent repository
description: Ran git status, branch, log, and remote commands in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mtbjugqk_dbd72729a917
tags: ["git status", "git branch", "git remote", "hermes-agent", "version control", "commandrun"]
timestamp: 2026-08-27T13:19:19.865144+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

The agent ran a series of git commands to inspect the repository state of the hermes-agent project. It confirmed the active branch is tg-main with 6 unpushed commits ahead of origin/main, the working tree is clean, the latest release is v0.20.6 dated 2026.8.27, and two remotes are configured (origin and tg). This establishes baseline repository context before further work.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Current branch: tg-main, commit 5bb6ed2f86 (Merge remote-tracking branch 'origin/main' into tg-main)
- Branch tg-main is ahead of origin/main by 6 commits; working tree clean
- Most recent commit: 5bb6ed2f86; previous: 5fc308a707 chore: release v0.20.6 (2026.8.27)
- Remote origin: https://github.com/NousResearch/hermes-agent.git (fetch and push)
- Remote tg: git@github.com:tgunr/hermes-agent.git (fetch and push)
- Local branches include ai/fix-profile-sidebar-refresh, feat/apple-foundation-models-support, fix/bluebubbles-standalone-send-port-collision, fix/desktop-forget-dead-remembered-session, fix/gateway-profile-terminal-cwd, local, local-old-2026-08-02, main, main-old-2026-08-02, route_command

## Concepts
- git status
- git branch
- git remote
- hermes-agent
- version control

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
