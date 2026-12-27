---
type: file_edit
title: Patched references/patch-stack-replay.md with git workflow guidance
description: skill_manage applied 3 patch operations to the git-workflows section
resource: agentmemory://observation/obs_mxizbk9r_2249ef2cac51
tags: ["git rebase", "patch stack replay", "git-workflows", "git checkout", "file_edit"]
timestamp: 2026-12-11T12:45:44.415751+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The skill_manage tool applied three patches to references/patch-stack-replay.md, expanding the git-workflows section with instructions for handling duplicate commits during stack replay, rebasing long-lived topic branches onto a rewritten stack, and auditing results with test suites and range-diff. All operations succeeded.

## Facts
- File: references/patch-stack-replay.md
- 3 patch operations applied, all successful
- Tool: skill_manage, duration 391ms, status ok
- Added guidance: stage corrected file with current pick instead of aborting replay when fix discovered later
- Added guidance: use `git checkout <target> -- <file>` for duplicate picks already on target
- Added section on landing topic branches that re-carry the stack via rebase and skip lists
- Added audit guidance: run Python and TypeScript suites; use `git range-diff` cautiously on multi-GB partial clones

## Concepts
- git rebase
- patch stack replay
- git-workflows
- git checkout

## Files
- `references/patch-stack-replay.md`

_Importance: 5 · Confidence: 1_
