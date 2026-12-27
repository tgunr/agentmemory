---
type: file_edit
title: Update mini-suspend.sh to reference /mini-restore instead of /resume-mini
description: Shell script patch at /Users/davec/.hermes/scripts/mini-suspend.sh
resource: agentmemory://observation/obs_mta5109m_fcf96865b40d
tags: ["shell script patching", "command reference update", ".sh file editing", "file_edit"]
timestamp: 2026-08-26T13:36:44.691721+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

A patch command replaced the user-facing instruction "/resume-mini" with "/mini-restore" in the completion message of mini-suspend.sh, updating which command users should run when returning to the mini. No script logic was changed, only the echoed guidance text.

## Facts
- Path: /Users/davec/.hermes/scripts/mini-suspend.sh
- Replaced text: /resume-mini → /mini-restore in echo statement
- Patch mode: replace, replace_all: false
- Operation succeeded; lint skipped (no linter for .sh files)
- Diff applied near line 107 of the script

## Concepts
- shell script patching
- command reference update
- .sh file editing

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 4 · Confidence: 1_
