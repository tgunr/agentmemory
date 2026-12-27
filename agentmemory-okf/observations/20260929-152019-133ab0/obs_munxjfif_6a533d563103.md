---
type: FileRead
title: Git state inspection of hermes-agent repository
description: Reading /tmp/recon1.txt showing branch divergence and remotes
resource: agentmemory://observation/obs_munxjfif_6a533d563103
tags: ["git repository state", "branch divergence", "hermes-agent", "remote tracking", "_module_hermes_argv", "_resolve_hermes_bin", "fileread"]
timestamp: 2026-09-30T09:55:36.133155+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

A reconnaissance file was read showing the git state of the hermes-agent repository. The local main branch is significantly diverged from origin/main (1207 commits behind) and tg/main, with unique commits about kanban launcher fallback and slash command argument substitution. The origin/main branch contains module argv propagation and hermes binary resolution functions.

## Facts
- Repository remotes: origin (https://github.com/NousResearch/hermes-agent.git) and tg (git@github.com:tgunr/hermes-agent.git)
- HEAD is on main branch
- main vs origin/main: 2 commits ahead (main-only), 1207 commits behind (origin-only)
- Two main-only commits: 965e649eab fix(kanban): fall back to installation-bound launcher for worker spawns, and 09e6f93390 fix(quick_commands): substitute $1/$@ args in slash command dispatch
- origin/main tip: f42f579cf8 merge PR #128011 from rroverin/fix/escape-drift-newline-doubling
- tg/main tip: 8630981230 fix(quick_commands): substitute $1/$@ args in slash command dispatch
- main vs tg/main: 20651 commits ahead, 1 behind
- origin/main contains _module_hermes_argv, _propagate_module_import_root, and _resolve_hermes_bin functions
- tg remote branches include tg/main, tg/local, and several fix branches

## Concepts
- git repository state
- branch divergence
- hermes-agent
- remote tracking
- _module_hermes_argv
- _resolve_hermes_bin

## Files
- `/tmp/recon1.txt`

_Importance: 4 · Confidence: 1_
