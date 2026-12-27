---
type: Observation
title: Viewed git-workflows skill documentation
description: skill_view tool retrieved git-workflows skill content (task_id: f7ba017f-aab1-4f4b-9288-c281cf1b6597)
resource: agentmemory://observation/obs_mxixwnxk_6f3b9d8dbe68
tags: ["git-workflows", "Git workflows", "remote branch detection", "merge conflict resolution", "observation"]
timestamp: 2026-12-11T12:06:09.704426+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the git-workflows skill, which provides class-level Git guidance for staging, committing, branch synchronization, merges, and conflict resolution. The documentation emphasizes verifying remote HEAD branches before merging, avoiding ref ambiguity from local branches shadowing remotes, and using full ref paths when merging upstream into long-lived forks.

## Facts
- Tool: skill_view, input name: git-workflows, status: ok, duration: 67ms
- Skill description: "Use when staging commits, merging, or resolving conflicts."
- Content covers remote branch detection, ref ambiguity with local branches shadowing remote refs, and merging fast-moving upstream into long-lived forks
- Merge procedure includes fetch/prune, checking upstream HEAD, listing unique commits with git log, deleting stale shadow branches, merging via full ref paths, and proving nothing was lost post-merge
- Additive config files (.gitignore, ignore lists, manifests) should usually resolve to BOTH sides during conflict resolution

## Concepts
- git-workflows
- Git workflows
- remote branch detection
- merge conflict resolution

_Importance: 4 · Confidence: 1_
