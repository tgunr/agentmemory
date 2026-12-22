---
type: CommandRun
title: Hermes Agent git branch and remote state inspected
description: Repository /Users/davec/.hermes/hermes-agent on branch main
resource: agentmemory://observation/obs_munx5mnm_289f16e29c9b
tags: ["git upstream tracking", "git remote configuration", "branch divergence", "commit history comparison", "commandrun"]
timestamp: 2026-09-30T09:44:52.208845+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes Agent git repository to determine branch and remote relationships. Local main is at 965e649eab, tracks tg/main, and has two commits ahead of origin/main, while tg/main is not an ancestor of main and diverges significantly from origin/main with counts 1 and 21856.

## Facts
- Repository path: /Users/davec/.hermes/hermes-agent; HEAD is branch main at commit 965e649eab dated 2026-09-30 04:39:58 -0500 with message fix(kanban): fall back to installation-bound launcher for worker spawns.
- Remotes: origin is https://github.com/NousResearch/hermes-agent.git for fetch and push; tg is git@github.com:tgunr/hermes-agent.git for fetch and push.
- Local main tracks tg/main; two commits on main beyond origin/main are 965e649eab and 09e6f93390, the latter with message fix(quick_commands): substitute $1/$@ args in slash command dispatch.
- tg/main is not an ancestor of main; git rev-list --left-right --count tg/main...origin/main returned 1 21856.
- Upstream mappings include main -> tg/main, local -> tg/local, local-old-2026-08-02 -> tg/main, tg-main -> origin/main, and fix/gateway-profile-terminal-cwd -> tg/fix/gateway-profile-terminal-cwd.
- Branches with no upstream include ai/fix-profile-sidebar-refresh, feat/apple-foundation-models-support, fix/bluebubbles-standalone-send-port-collision, fix/desktop-forget-dead-remembered-session, main-old-2026-08-02, and route_command.

## Concepts
- git upstream tracking
- git remote configuration
- branch divergence
- commit history comparison

_Importance: 4 · Confidence: 1_
