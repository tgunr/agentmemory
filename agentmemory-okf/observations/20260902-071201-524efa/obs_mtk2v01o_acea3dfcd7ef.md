---
type: file_edit
title: Update hermes-workspace-context pitfalls
description: Updating skill documentation to prevent common agent misconceptions
resource: agentmemory://observation/obs_mtk2v01o_acea3dfcd7ef
tags: ["tool drift", "system-prompt anchor", "working directory synchronization", "git branch ambiguity", "file_edit"]
timestamp: 2026-09-02T12:33:47.000318+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 6
confidence: 1
---
# Summary

The documentation for the `hermes-workspace-context` skill was patched to include critical warnings about shell/anchor drift and git branch ambiguity. This helps prevent the agent from making false assumptions about its current working directory and repository state.

## Facts
- Session "location" is the system-prompt anchor, which may differ from the live shell's `pwd` due to tool drift.
- Diagnosis of anchor location should use `terminal.cwd` and launch directory rather than `pwd`.
- Warning against inventing git branches based on ambiguous phrasing (e.g., "local branch" might refer to a literal branch named `local`).
- `hermes desktop --cwd` is a launch-time parameter, not a live project switcher.

## Concepts
- tool drift
- system-prompt anchor
- working directory synchronization
- git branch ambiguity

## Files
- `SKILL.md`

_Importance: 6 · Confidence: 1_
