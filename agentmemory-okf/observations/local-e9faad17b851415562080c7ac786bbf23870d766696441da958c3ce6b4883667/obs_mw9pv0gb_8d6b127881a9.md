---
type: discovery
title: Skill View: git-workflows
description: Retrieving specialized Git workflow guidelines
resource: agentmemory://observation/obs_mw9pv0gb_8d6b127881a9
tags: ["git workflows", "ref ambiguity", "remote branch detection", "git merge conflict resolution", "upstream/downstream synchronization", "discovery"]
timestamp: 2026-11-09T20:31:17.767556+00:00
source: agentmemory
session_id: local-e9faad17b851415562080c7ac786bbf23870d766696441da958c3ce6b4883667
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'git-workflows' skill content. This provides critical procedural knowledge for handling complex Git scenarios like remote branch detection, resolving ref ambiguity, and safely merging upstream changes into a fork.

## Facts
- Guidelines emphasize verifying remote HEAD branches (e.g., main vs master) before merging.
- Warns about ref ambiguity where local branches shadow remote refs (e.g., local branch 'gh' shadowing remote 'gh/main').
- Provides a specific workflow for merging fast-moving upstreams into forks to prevent data loss.
- Recommends using full ref paths (refs/remotes/...) to resolve ambiguity.
- Suggests verification steps after merging using git diff --check and checking for unresolved conflict markers.

## Concepts
- git workflows
- ref ambiguity
- remote branch detection
- git merge conflict resolution
- upstream/downstream synchronization

_Importance: 5 · Confidence: 1_
