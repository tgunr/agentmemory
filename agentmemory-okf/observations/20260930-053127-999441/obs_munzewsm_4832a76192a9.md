---
type: Observation
title: Git recovery skill loaded for diagnosing lost code changes
description: Loaded skill git-recovery v1.0.0 for missing code after merges or rebases
resource: agentmemory://observation/obs_munzewsm_4832a76192a9
tags: ["git recovery", "silent merge drop", "rebase conflict resolution", "git log -S pickaxe search", "merge-base mismatch", "graft-on-refactor", "observation"]
timestamp: 2026-09-30T10:48:04.483666+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 2
confidence: 1
---
# Summary

The git-recovery skill was loaded to handle code that disappeared after an upstream merge or rebase. It provides diagnostic commands to verify whether commits and file content ever existed, explains silent conflict-resolution drops, and recommends manual reapplication over repeating the merge.

## Facts
- Skill git-recovery v1.0.0 by Hermes Agent, license MIT, describes diagnosing and recovering lost code changes in git including silent merge drops, orphaned commits, and missing code after upstream merges.
- Diagnostic workflow: search commit messages with git log --oneline --all and grep; search code history with git log --all -S unique_string -- path/to/file; inspect a commit with git show commit -- path/to/file; inspect changes between your commit and HEAD with git log your_commit..HEAD -- path/to/file; check branch topology with git branch --contains commit.
- Common root cause is a silent drop during merge or rebase conflict resolution: your commit remains reachable in git history but its contributions to affected files are gone because the resolver kept only the upstream version.
- A particularly insidious variant is when an upstream diff uses the wrong merge-base, so auto-resolution never sees your version and no conflict or warning appears.
- Recovery is usually manual: inspect your original commit diff with git show commit -- path/to/file and re-apply the needed additions to the current file rather than rerunning the full merge.
- Plain git log alone will not catch silent drops because the commit is still reachable; use -S on the file's actual content to verify whether the changes are present.
- For a graft-on-refactor where both a small commit and a large refactor must survive, take the larger refactor as the base with git checkout --theirs -- path/to/file, then re-adapt and re-apply the small commit's diff manually.

## Concepts
- git recovery
- silent merge drop
- rebase conflict resolution
- git log -S pickaxe search
- merge-base mismatch
- graft-on-refactor

_Importance: 2 · Confidence: 1_
