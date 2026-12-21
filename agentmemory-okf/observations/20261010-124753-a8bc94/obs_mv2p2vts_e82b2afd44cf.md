---
type: Observation
title: Patch git-workflows skill with pick-by-pick rebase guide
description: skill_manage patch added conflict-resolution guidance to the git-workflows skill
resource: agentmemory://observation/obs_mv2p2vts_e82b2afd44cf
tags: ["git rebase", "patch-stack conflict resolution", "partial clone prefetch", "import restoration", "skill patch", "observation"]
timestamp: 2026-10-10T17:55:19.838312+00:00
source: agentmemory
session_id: 20261010_124753_a8bc94
importance: 6
confidence: 1
---
# Summary

A post_tool_call hook captured a successful patch to the git-workflows skill that adds a pick-by-pick guide for resolving long rebases onto a fast-moving upstream. The section covers intent-faithful conflict resolution, import restoration after refactors, byte comparison, removing dead tests, and prefetching picks in partial clones. This matters because lazy fetching mid-rebase and incorrect conflict resolution commonly break long personal commit chains.

## Facts
- Patched skill 'git-workflows'; 1 operation applied with success=true.
- Inserted a '## Resolving a long patch-stack rebase (pick-by-pick)' section before the '## References' section.
- Resolve each conflict to the pick's own commit intent, not blindly ours/theirs; inspect the pick diff with git show <pick-sha> or git rebase --show-current-patch.
- After upstream refactors such as module splits or helper deletion, grep callers and restore missing imports at the pick's point; validate with python -c 'import ast; ast.parse(open(f).read())' plus a real import.
- Byte-compare a rewritten file to the pick version with git show <pick-sha>:<path> | shasum against the worktree.
- Use git rm for test files deleted upstream and absent from the feature branch instead of resurrecting conflict content.
- In partial clones, prefetch remaining picks: parse git-rebase-todo via grep '^pick' <gitdir>/rebase-merge/git-rebase-todo | awk '{print $2}' and batch git fetch <remote> <sha>….
- References: references/rebase-partial-clone.md for promisor-fetch triage and references/merge-conflict-resolution.md for bulk resolution.

## Concepts
- git rebase
- patch-stack conflict resolution
- partial clone prefetch
- import restoration
- skill patch

## Files
- `references/rebase-partial-clone.md`
- `references/merge-conflict-resolution.md`

_Importance: 6 · Confidence: 1_
