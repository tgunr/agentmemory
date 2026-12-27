---
type: FileRead
title: Read of update_cmd.py rollback and branch-switch guard logic
description: Lines 940-1016 of hermes_cli/update_cmd.py
resource: agentmemory://observation/obs_mt5hx0ut_2d36d18f0a84
tags: ["rollback safety", "git branch guard", "parked branch auto-switch", "git cherry", "fileread"]
timestamp: 2026-08-23T07:38:42.961796+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 3
confidence: 1
---
# Summary

Read the tail of update_cmd.py covering rollback error handling, branch head labeling, and the parked branch auto-switch guard. This guard prevents silent code drift by deciding whether it is safe to auto-switch a parked feature branch back to the update target, with specific contracts for clean trees, unmerged commits, and unsafe cases.

## Facts
- Rollback swap failures log a warning then re-raise; backup cleanup is best-effort and never fatal
- _branch_head_label returns "<branch> @ <short-sha>" or None, never raises, labels detached HEAD as "detached"
- _assess_parked_branch_switch returns (True, "") when tree is clean and branch commits are contained in origin/target via git cherry
- Returns (True, "unmerged:<count>") when clean but branch has unmerged commits; switching is safe but caller must print a loud notice
- References live incident 2026-08-17 where a stale feature branch caused silent drift behind main after hermes update

## Concepts
- rollback safety
- git branch guard
- parked branch auto-switch
- git cherry

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`

_Importance: 3 · Confidence: 1_
