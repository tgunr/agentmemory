---
type: CommandRun
title: Git branch comparison across Hermes agent feature branches
description: Ran git rev-list/log against main for 6 branches in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiy0i06_ebcd083bc1d3
tags: ["git branch comparison", "feature branch divergence", "project hierarchy (parent_id)", "Hermes agent repository", "commandrun"]
timestamp: 2026-12-11T12:09:08.646094+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A terminal command compared six feature branches against main in the Hermes agent repository to assess divergence and recent work. The output reveals parallel development of project hierarchy features across multiple branches, with projects/nesting appearing most advanced (nested projects end-to-end). This matters for understanding which branches contain unique hierarchy work that may need consolidation or rebasing.

## Facts
- Command executed successfully in ~/.hermes/hermes-agent (exit_code 0, 532ms)
- Branches compared: projects/nesting, develop, merge_project, update_hermes_0234, projects/hierarchy, local
- projects/nesting is 36 commits ahead of main, includes "create and re-parent nested projects end to end"
- projects/hierarchy is 17 commits ahead (25992 behind), local is 15 ahead; both share hierarchy commits with different hashes
- develop and merge_project are 18 ahead; update_hermes_0234 is 16 ahead, all 10144 behind main
- Key themes: project parent/child hierarchy (parent_id), sidebar/status bar rendering (Step 4), Ollama context length fixes, desktop i18n

## Concepts
- git branch comparison
- feature branch divergence
- project hierarchy (parent_id)
- Hermes agent repository

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
