---
type: discovery
title: Viewed git-workflows skill documentation
description: skill_view tool returned Git workflows class-level skill content
resource: agentmemory://observation/obs_mxiwdpqn_d1b37012e992
tags: ["Git workflows", "remote branch detection", "ref ambiguity", "merge conflict resolution", "discovery"]
timestamp: 2026-12-11T11:23:25.967982+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The agent retrieved the git-workflows skill definition via skill_view, obtaining structured guidance on Git operations including remote branch detection, ref ambiguity handling, upstream merging into long-lived forks, and conflict resolution. This matters because it establishes the project's conventions for safe merge practices and avoiding lost work during fork synchronization.

## Facts
- Tool skill_view invoked with name "git-workflows"; status ok, no error
- Skill covers staging/committing, branch synchronization, merges, and conflict resolution
- Remote HEAD branch detection: never assume master; check every remote via git remote show <r> | grep 'HEAD branch'
- Ref ambiguity: local refs/heads shadows refs/remotes; diagnose with git show-ref, workaround with full ref paths
- Upstream merge order: fetch --prune, verify upstream HEAD, list unique commits, delete stale shadow branches, merge full ref path
- Additive config files (.gitignore, manifests, manifests) usually resolved by keeping BOTH sides
- Post-merge verification: git diff --stat should be empty for unchanged files; confirm port/fix commits remain in history

## Concepts
- Git workflows
- remote branch detection
- ref ambiguity
- merge conflict resolution

_Importance: 3 · Confidence: 1_
