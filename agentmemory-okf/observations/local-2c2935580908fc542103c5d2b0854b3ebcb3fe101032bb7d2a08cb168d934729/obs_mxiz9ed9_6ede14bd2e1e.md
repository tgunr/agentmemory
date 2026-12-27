---
type: decision
title: git-workflows skill updated with rebase safety rules
description: skill_manage patch added duplicate-pick and silent-revert guidance
resource: agentmemory://observation/obs_mxiz9ed9_6ede14bd2e1e
tags: ["git rebase", "git cherry", "git cherry-pick", "git merge-base", "git rev-list", "duplicate commit pick", "silent revert", "decision"]
timestamp: 2026-12-11T12:44:03.453703+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook recorded a skill_manage patch to the git-workflows skill, inserting two new rebase safety rules about duplicate cherry-picks and silent reverts while shifting subsequent rules down. The patch applied successfully with no error, codifying team guidance on git rebase workflows.

## Facts
- skill_manage patched the "git-workflows" skill with one operation
- Added rule 4: duplicate pick resolving to target's version; use git checkout <target-branch> -- <file> for conflict-resolved copies
- Added rule 5: later duplicate pick can silently revert an earlier unique hunk; re-apply as a new commit at the tip
- Existing rules renumbered: lint debt cleanup became rule 6, merge-base/prove-where-landed became rule 7
- Operation succeeded, task_id 7ecb3191-9790-4388-b1f1-89186d463f13, no errors

## Concepts
- git rebase
- git cherry
- git cherry-pick
- git merge-base
- git rev-list
- duplicate commit pick
- silent revert

## Files
- `git-workflows`

_Importance: 5 · Confidence: 1_
