---
type: Observation
title: Update git-recovery skill documentation
description: Patching documentation for git recovery workflows
resource: agentmemory://observation/obs_mvvln6l4_82b9dd31f130
tags: ["git recovery", "git log -S", "feature gating", "dirty working tree", "merge conflict resolution", "observation"]
timestamp: 2026-10-30T23:24:27.536443+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 5
confidence: 1
---
# Summary

The 'git-recovery' skill documentation was patched to provide more robust debugging procedures. It now includes instructions for handling scenarios where code is hidden by conditional guards rather than deleted, and warns against reverting commits when an agent's work is currently in an uncommitted state.

## Facts
- Updated 'git-recovery' skill with detailed diagnostic workflows.
- Added guidance on distinguishing between deleted code and gated features (logic guards).
- Included specific git commands for searching removed symbols (git log -S) and inspecting dirty trees.
- Emphasized the importance of checking uncommitted work when multiple agents are active.

## Concepts
- git recovery
- git log -S
- feature gating
- dirty working tree
- merge conflict resolution

_Importance: 5 · Confidence: 1_
