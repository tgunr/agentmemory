---
type: file_edit
title: Git-workflows documentation updated with patch-stack rebase guidance
description: post_tool_call hook result for multi-operation edit on git-workflows
resource: agentmemory://observation/obs_mxixxgsu_c636f1e86613
tags: ["git rebase", "patch stack", "upstream sync", "conflict resolution", "direnv", "file_edit"]
timestamp: 2026-12-11T12:06:47.118125+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook returned a successful multi-operation edit on git-workflows documentation. A large section was added instructing users to rebase (never merge) patch-stack trunks against upstream/main, with steps for fetching, safety branches, verification via git rev-list and git merge-base, topic branch rebasing, and direnv allow handling. Two reference bullets were removed and a stale submodules.md link was stripped. Separately, new content about resolving patch-stack replay picks was written, targeting the SKILL.md section on long rebase resolution.

## Facts
- Tool call succeeded: status ok, is_error false, duration 719ms, task_id f7ba017f-aab1-4f4b-9288-c281cf1b6597
- Added section "Syncing the trunk of a patch stack" to git-workflows, instructing to rebase (never merge) patch-stack trunks against upstream/main
- Rebase procedure includes: confirm branch/cleanliness, resolve upstream remote via git remote -v, git fetch upstream --prune, read behind/ahead counts with git rev-list --left-right --count, create backup branch, GIT_EDITOR=true git rebase upstream/main, verify landing counts and merge-base
- Documentation warns never to merge upstream into trunk because merge commits force repeated conflict re-resolution and hide dropped commits from git cherry audit
- Removed stale "See references/submodules.md" reference from a git status timeout note
- Deleted two reference bullets for references/submodules.md and references/multi-repo-history-join.md
- Wrote new content "Patch-stack replay: resolving picks" with per-pick conflict resolution procedure, intended as depth for SKILL.md section "Resolving a long patch-stack rebase"
- Content notes direnv may block .envrc after rebase changing .envrc/flake.*, requiring direnv allow . before pnpm/vitest gates

## Concepts
- git rebase
- patch stack
- upstream sync
- conflict resolution
- direnv

## Files
- `git-workflows`

_Importance: 5 · Confidence: 1_
