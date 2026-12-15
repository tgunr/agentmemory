---
type: discovery
title: Retrieve git-workflows skill documentation
description: Skill view tool call for git workflow guidance
resource: agentmemory://observation/obs_mwwj7qsa_2bc73b6dae1d
tags: ["Git workflows", "remote branch detection", "ref ambiguity", "fast-forward merge", "conflict resolution", "git-workflows", "discovery"]
timestamp: 2026-11-25T19:43:56.506175+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The agent retrieved the 'git-workflows' skill documentation to understand best practices for managing Git remotes, avoiding ref ambiguity, and safely merging upstream changes into forks.

## Facts
- Skill name: git-workflows
- Covers remote branch detection, ref ambiguity, and merging strategies
- Advises checking all remotes for the correct HEAD branch (e.g., origin vs upstream)
- Warns against local branches shadowing remote refs (e.g., local branch 'gh' shadowing 'gh/main')
- Recommends using full ref paths (refs/remotes/...) to resolve ambiguity
- Provides verification steps after merges using git diff and git log

## Concepts
- Git workflows
- remote branch detection
- ref ambiguity
- fast-forward merge
- conflict resolution
- git-workflows

_Importance: 4 · Confidence: 1_
