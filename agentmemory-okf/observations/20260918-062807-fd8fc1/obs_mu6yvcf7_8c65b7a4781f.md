---
type: CommandRun
title: Git remote and branch config inspected in hermes-agent repo
description: Ran terminal command in ~/.hermes/hermes-agent to check hooks, branch tracking, and remotes
resource: agentmemory://observation/obs_mu6yvcf7_8c65b7a4781f
tags: ["git remote configuration", "branch tracking", "git hooks", "commandrun"]
timestamp: 2026-09-18T13:00:46.625228+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

A Python terminal command inspected the git state of ~/.hermes/hermes-agent. It found no .git/hooks directory, and revealed that local branch tracks remote tg (git@github.com:tgunr/hermes-agent.git) on refs/heads/local, alongside an origin remote pointing to NousResearch/hermes-agent.git.

## Facts
- ~/.hermes/hermes-agent/.git/hooks/ is not a directory; no custom git hooks present
- git config branch.local.remote = tg
- git config branch.local.merge = refs/heads/local
- Remote origin = https://github.com/NousResearch/hermes-agent.git (fetch and push)
- Remote tg = git@github.com:tgunr/hermes-agent.git (fetch and push)
- Command executed on remote kernel, execution_count 38, duration 11.3s, status success

## Concepts
- git remote configuration
- branch tracking
- git hooks

## Files
- `~/.hermes/hermes-agent/.git/hooks/`
- `~/.hermes/hermes-agent/.git/config`

_Importance: 4 · Confidence: 1_
