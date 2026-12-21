---
type: CommandRun
title: git status shows local branch ahead by 6427 commits
description: hermes-agent repository at /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mto4ivs6_d8a0bc838111
tags: ["git status", "git branch", "git remote", "version control", "repositorio", "commandrun"]
timestamp: 2026-09-05T08:31:25.540461+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 3
confidence: 1
---
# Summary

Ran git status, branch, and remote -v in the hermes-agent repository. The local branch is significantly ahead of its remote tracking branch tg/local by 6427 commits with a clean working tree. Two remotes are configured: origin pointing to NousResearch/hermes-agent over HTTPS and tg pointing to tgunr/hermes-agent over SSH.

## Facts
- Current branch: local
- Branch is ahead of 'tg/local' by 6427 commits
- Working tree clean, nothing to commit
- Remote 'origin': https://github.com/NousResearch/hermes-agent.git (fetch and push)
- Remote 'tg': git@github.com:tgunr/hermes-agent.git (fetch and push)

## Concepts
- git status
- git branch
- git remote
- version control
- repositorio

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
