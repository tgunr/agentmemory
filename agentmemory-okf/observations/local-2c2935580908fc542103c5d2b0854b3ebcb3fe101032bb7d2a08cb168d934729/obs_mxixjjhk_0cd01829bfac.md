---
type: CommandRun
title: Git diff reveals parent/child hierarchy added to project store
description: Inspected commit 71b7aeb3a5 in tui_gateway/project_tree.py
resource: agentmemory://observation/obs_mxixjjhk_0cd01829bfac
tags: ["parent/child hierarchy", "project tree roll-up", "git cherry-pick", "commandrun"]
timestamp: 2026-12-11T11:55:57.416519+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command inspected git commit 71b7aeb3a5, which implements parent/child hierarchy in the Hermes project store. The diff modifies tui_gateway/project_tree.py to pass parent_id into project nodes and adds descendant roll-up logic so parent projects reflect aggregate session counts, tokens, cost, and last active time from their entire subtree.

## Facts
- Command ran in ~/.hermes/hermes-agent: git show 71b7aeb3a5 -- tui_gateway/project_tree.py
- Commit 71b7aeb3a570b1c83fea6ed4d7b69e6a0b3c2505 by Dave Carlton, dated Tue Nov 24 16:08:29 2026 -0600
- Commit message: feat(projects): add parent/child hierarchy to project store (parent_id), cherry-picked from 78088cb5ade94a034ad070091345b5abef4a07b9
- Added parent_id=project.get("parent_id") to the _project_node call in build_tree()
- Added roll-up logic that aggregates sessionCount, totalTokens, totalCostUsd, and lastActive from descendants to parent projects
- Roll-up uses depth memoization and processes nodes deepest-first so parents include all children's aggregated values

## Concepts
- parent/child hierarchy
- project tree roll-up
- git cherry-pick

## Files
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
