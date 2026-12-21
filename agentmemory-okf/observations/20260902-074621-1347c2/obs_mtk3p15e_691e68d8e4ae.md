---
type: Observation
title: Git recovery skill loaded for lost code changes
description: Skill view for git-recovery v1.0.0
resource: agentmemory://observation/obs_mtk3p15e_691e68d8e4ae
tags: ["git recovery", "silent merge drop", "git log -S content search", "merge conflict resolution", "rebase history rewriting", "stash patch recovery", "git reset --hard", "TCC-blocked volume mount", "observation"]
timestamp: 2026-09-02T12:57:08.110260+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 2
confidence: 1
---
# Summary

The git-recovery skill was loaded to help diagnose missing code after upstream merges or rebases. It emphasizes that a commit can remain in history while its changes are silently dropped, so content-based searches and branch topology checks are required. Recovery generally favors manually re-applying the original diff rather than re-running the merge.

## Facts
- The git-recovery skill version 1.0.0, authored by Hermes Agent under MIT license, diagnoses and recovers lost code changes caused by silent merge drops, orphaned commits, or missing code after upstream merges.
- Diagnostic commands include searching commit messages with git log --oneline --all and grep, finding code additions or deletions with git log --all -S unique_string -- path, inspecting a commit with git show commit -- path, checking commits between a commit and HEAD with git log commit..HEAD -- path, and checking branch containment with git branch --contains commit.
- Root cause is silent drop during merge or rebase conflict resolution: a local commit remains reachable in the DAG while its diff contributions to affected files disappear; git log alone can miss this, so content-based -S searches on the actual file are needed.
- Upstream PR diffs may use the wrong merge-base, causing an auto-resolver to pick the upstream side without surfacing a conflict; this is the most insidious variant and changes can vanish with no warning.
- Recovery usually means manually re-applying the original commit diff instead of re-running the full merge or cherry-pick after the fact.
- For a corrupted merge, stash the uncommitted feature with git stash push -u -m port -- files, reset --hard to the pre-merge tip on the native filesystem, never on a TCC-blocked /Volumes/* mount, capture the port with git diff HEAD -- a.scad b.scad to /tmp/port.patch, and verify it on a throwaway copy before applying.

## Concepts
- git recovery
- silent merge drop
- git log -S content search
- merge conflict resolution
- rebase history rewriting
- stash patch recovery
- git reset --hard
- TCC-blocked volume mount

_Importance: 2 · Confidence: 1_
