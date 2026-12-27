---
type: CommandRun
title: Git status in hermes-agent shows large working-tree diff
description: Branch working tree has many modified and added files across acp_adapter/ and agent/
resource: agentmemory://observation/obs_mto4n5x1_ee64c3c7aea8
tags: ["git status", "merge conflicts", "working tree changes", "commandrun"]
timestamp: 2026-09-05T08:34:45.292881+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 4
confidence: 1
---
# Summary

Ran a combined git status and conflict check in the hermes-agent repository. The working tree contains extensive modifications and new files across adapter and agent modules, with no merge conflicts detected in the visible portion. The output was truncated, so the complete change set is not fully captured.

## Facts
- Workdir: /Users/davec/.hermes/hermes-agent
- Command checked git status --short plus conflicted files via git diff --name-only --diff-filter=U
- No conflicted (unmerged) files were reported before output truncation
- Many files show M (modified) and A (added) status, including acp_adapter/*.py and agent/*.py
- Output was truncated; full file list not captured

## Concepts
- git status
- merge conflicts
- working tree changes

## Files
- `acp_adapter/server.py`
- `agent/agent_runtime_helpers.py`

_Importance: 4 · Confidence: 1_
