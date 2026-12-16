---
type: CommandRun
title: Inspect project versions and remotes
description: Checking pyproject.toml, package.json, and git configuration
resource: agentmemory://observation/obs_mxm09xyl_b026241ba3b0
tags: ["version management", "git remotes", "pyproject.toml", "commandrun"]
timestamp: 2026-12-13T15:35:46.989409+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 3
confidence: 1
---
# Summary

The user ran a compound command to identify current project versions and git remote configurations. This establishes the baseline versioning state and confirms the fork/upstream relationship for the hermes-agent repository.

## Facts
- pyproject.toml version is 0.0.0
- apps/desktop/package.json version is 0.0.0
- Git remote 'origin' points to git@github.com:tgunr/hermes-agent.git
- Git remote 'upstream' points to https://github.com/NousResearch/hermes-agent.git

## Concepts
- version management
- git remotes
- pyproject.toml

## Files
- `pyproject.toml`
- `apps/desktop/package.json`

_Importance: 3 · Confidence: 1_
