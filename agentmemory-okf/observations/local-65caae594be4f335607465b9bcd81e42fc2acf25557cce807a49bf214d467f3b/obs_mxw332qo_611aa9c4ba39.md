---
type: file_write
title: Created launchd plist template for opportunity scanner
description: Daily 07:00 local-time job running opportunity_scanner module
resource: agentmemory://observation/obs_mxw332qo_611aa9c4ba39
tags: ["launchd plist", "scheduled task", "opportunity scanner", "file_write"]
timestamp: 2026-12-20T16:52:07.200343+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

A launchd plist template was created to schedule a daily opportunity scan at 07:00 local time. It invokes the opportunity_scanner Python module once per run with a config path, redirecting output to log files and running at low priority. The template uses placeholder tokens to be substituted during installation.

## Facts
- File written to /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/scheduler/com.carltoncrafted.opportunity-scanner.plist (1669 bytes)
- Label is com.carltoncrafted.opportunity-scanner and runs `python -m opportunity_scanner run --once --config @CONFIG@`
- StartCalendarInterval triggers daily at Hour 7, Minute 0 with RunAtLoad false
- Template placeholders @PYTHON@, @PROJECT_DIR@, @CONFIG@ are substituted by install-launchd.sh
- WorkingDirectory is @PROJECT_DIR@; stdout/stderr go to @PROJECT_DIR@/logs/scan.out.log and scan.err.log
- ProcessType Background, LowPriorityIO true, Nice 5; PATH and LANG environment variables set

## Concepts
- launchd plist
- scheduled task
- opportunity scanner

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/scheduler/com.carltoncrafted.opportunity-scanner.plist`

_Importance: 4 · Confidence: 1_
