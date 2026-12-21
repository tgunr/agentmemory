---
type: Observation
title: Git workflows skill loaded with remote merge safety guidance
description: Skill content for staging, branch sync, merging, and conflict resolution
resource: agentmemory://observation/obs_mwalqfrq_f8f2af15e7f7
tags: ["Git workflows", "remote HEAD detection", "upstream fork sync", "merge conflict resolution", "ref shadowing", "git merge verification", "observation"]
timestamp: 2026-11-10T11:23:31.969774+00:00
source: agentmemory
session_id: local-e1125060688edc01601a1c41bbcd4927aa4a0634cda8b94c012c878353651b60
importance: 4
confidence: 1
---
# Summary

The git-workflows skill was loaded to guide Git staging, branch synchronization, merging, and conflict resolution. Its main value is enforcing remote HEAD verification and safe merging for forks, including avoiding ref shadowing and proving that local commits survive merges.

## Facts
- Always verify each remote's HEAD branch before merging; do not assume master or main. Use git remote show <remote> | grep 'HEAD branch' for every remote, since a fork may have origin as a fork and another remote as upstream.
- Do not choose a remote branch merely because its name matches locally or is listed first; a stale upstream/main can be behind while upstream/master is live. Use git rev-list --left-right --count main...<ref>: a count like 408 0 means that ref is fully contained and is dead, not the branch to merge.
- Local branches can shadow remote refs: a local branch named gh alongside remote gh causes ambiguous gh/<branch> refs and warning refname 'gh/main' is ambiguous, with refs/heads/<x> taking precedence over refs/remotes/<x>/<y>. Diagnose with git show-ref | grep -E 'refs/(heads|remotes)/(<remote>)/(main|master)$'; work around by using full refs/remotes/gh/master and delete stale local shadows after verifying containment.
- For merging a fast-moving upstream into a long-lived fork: fetch with git fetch <upstream> --prune, verify upstream HEAD, list unique local work with git log --oneline <upstream-ref>..HEAD, delete stale shadowing branches using git merge-base --is-ancestor refs/heads/gh/master refs/remotes/gh/master before git branch -D, then merge via full ref path with a descriptive merge message.
- Resolve conflicts per hunk; for additive config files such as .gitignore, ignore lists, and manifests, both sides are often disjoint appends, so keep entries from both sides after inspecting git diff or git diff --cc.
- After committing the merge, prove local work was not lost: git diff <merge-sha> --stat -- <your key files/dirs> should be empty for code upstream did not legitimately change, git log --oneline -3 -- <file> must still show port/fix commits, and note untracked files from git status --short because they are not in the merge and can be lost later.
- Verify no leftover conflict markers or whitespace issues with git diff --check and git status --short | grep -E '^(UU|AA|DD)'; empty output from the status grep means no unresolved conflicts.

## Concepts
- Git workflows
- remote HEAD detection
- upstream fork sync
- merge conflict resolution
- ref shadowing
- git merge verification

_Importance: 4 · Confidence: 1_
