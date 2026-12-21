---
type: discovery
title: Git Workflows skill content retrieved
description: skill_view for git-workflows
resource: agentmemory://observation/obs_mwa6dm4l_66610024dd6b
tags: ["Git workflows", "remote branch detection", "ref ambiguity", "merge conflict resolution", "discovery"]
timestamp: 2026-11-10T04:13:39.522314+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 5
confidence: 1
---
# Summary

The agent viewed the git-workflows skill, which documents class-level Git workflows for staging, committing, branch synchronization, merges, and conflict resolution. The content emphasizes verifying remote HEAD branches per remote, handling ref ambiguity where local branches shadow remote refs, and a safe merge order for fast-moving upstreams into long-lived forks, including conflict resolution rules for additive files and post-merge verification steps.

## Facts
- Skill name: git-workflows; description: Use when staging commits, merging, or resolving conflicts.
- Always verify remote HEAD branch per remote with git remote show <r> | grep 'HEAD branch'; do not assume main or master.
- Local refs/heads/<x> shadows refs/remotes/<x>/<y>; diagnose with git show-ref | grep -E 'refs/(heads|remotes)/(<remote>)/(main|master)$'.
- Work around ambiguous refs using full paths like refs/remotes/gh/master; fix by deleting stale local shadow branches after containment check.
- Merge upstream into fork order: fetch --prune, check HEAD, list unique work via git log <upstream-ref>..HEAD, delete shadows, merge full ref path, resolve conflicts, verify nothing lost.
- For additive config files (.gitignore, ignore lists, manifests), correct conflict resolution is usually BOTH sides; inspect with git diff/--cc before choosing.
- Post-merge verification: git diff --check and git status --short | grep -E '^(UU|AA|DD)' must be empty; untracked files are not in the merge and can be lost.

## Concepts
- Git workflows
- remote branch detection
- ref ambiguity
- merge conflict resolution

_Importance: 5 · Confidence: 1_
