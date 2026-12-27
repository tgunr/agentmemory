---
type: discovery
title: Git workflows skill documentation retrieved
description: skill_view returned git-workflows content on staging, merging, and conflict resolution
resource: agentmemory://observation/obs_mxhrfw81_9ee1c1912ab5
tags: ["Git workflows", "merge conflict resolution", "remote branch detection", "ref ambiguity", "discovery"]
timestamp: 2026-12-10T16:17:23.425156+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The agent viewed the git-workflows skill documentation, which provides class-level guidance on staging, committing, branch synchronization, merges, and conflict resolution. The content emphasizes verifying remote HEAD branches before merging, avoiding local branch shadowing of remote refs, using full ref paths for merges, and proving no local work is lost after a merge. This establishes the project's conventions for safe Git operations.

## Facts
- skill_view invoked with name "git-workflows", status ok, duration 103ms
- Documentation covers remote HEAD branch detection using git remote show origin | grep 'HEAD branch'
- Ref ambiguity: local refs/heads shadows refs/remotes, causing ambiguous refname errors; local branch wins
- Merge procedure: fetch --prune, verify upstream HEAD, list unique commits with git log upstream-ref..HEAD, delete stale shadow branches after containment check, merge using full ref paths
- Additive config files (.gitignore, manifests) should typically keep BOTH sides during conflict resolution
- Post-merge verification: git diff --stat should be empty for unchanged files, git log must retain local fix/port commits

## Concepts
- Git workflows
- merge conflict resolution
- remote branch detection
- ref ambiguity

## Files
- `skill:git-workflows`

_Importance: 5 · Confidence: 1_
