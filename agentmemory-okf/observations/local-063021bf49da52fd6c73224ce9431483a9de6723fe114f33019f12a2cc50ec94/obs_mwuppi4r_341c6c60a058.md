---
type: CommandRun
title: Inspect git repository state
description: Checking branches, remotes, and status for hermes-agent
resource: agentmemory://observation/obs_mwuppi4r_341c6c60a058
tags: ["git branch -vv", "git remote -v", "git status", "branch divergence", "commandrun"]
timestamp: 2026-11-24T13:10:10.443928+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent executed a series of git commands to audit the repository state. This provides visibility into the local branch progress, remote tracking, and the significant divergence between the local upstream branch and the actual upstream repository.

## Facts
- Current local branch is 'local' (e9e4cc2543), which is ahead of 'origin/local' by 3 commits.
- The 'up/main' branch is behind 'upstream/main' by 3030 commits.
- Remotes are configured as 'origin' (tgunr/hermes-agent.git) and 'upstream' (NousResearch/hermes-agent.git).
- The working directory is currently clean (no status output).

## Concepts
- git branch -vv
- git remote -v
- git status
- branch divergence

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
