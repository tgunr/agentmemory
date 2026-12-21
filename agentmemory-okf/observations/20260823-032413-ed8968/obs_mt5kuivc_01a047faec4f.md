---
type: file_edit
title: Updated OKF mirror cron job script path
description: Hermes cron jobs configuration
resource: agentmemory://observation/obs_mt5kuivc_01a047faec4f
tags: ["cron job configuration", "file path migration", "Hermes agent memory hooks", "file_edit"]
timestamp: 2026-08-23T09:00:45.190008+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A patch operation updated the shell command in the agentmemory-okf-mirror cron job prompt, changing the script location due to a directory restructuring. The OKF mirror script now lives under /Volumes/AI/agentmemory-hooks/ instead of the old Servers/agentmemory-kilo-hooks/ path.

## Facts
- Replaced script path from /Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh to /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Affected cron job id: 9dfd463ca7d0, name: agentmemory-okf-mirror
- File modified: /Users/davec/.hermes/cron/jobs.json
- Patch succeeded with lint status ok
- Warning: file was modified on disk since last read; re-read before writing

## Concepts
- cron job configuration
- file path migration
- Hermes agent memory hooks

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
