---
type: file_edit
title: Set retention days before report writing in opportunity scanner
description: Patched runner.py to assign run.retention_days from policy.days before write_report
resource: agentmemory://observation/obs_mxw38gd2_088b24b3c1f5
tags: ["Python patching", "report generation", "report retention", "dry_run guard", "file_edit"]
timestamp: 2026-12-20T16:56:18.134265+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

A small edit was made to the opportunity scanner runner so retention days are populated before the report is generated. This ensures run.retention_days is available for reporting and downstream retention logic while dry runs remain unchanged.

## Facts
- Patched file: /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/runner.py
- Added line run.retention_days = policy.days inside the if not dry_run block
- Inserted immediately before write_report(run, reports_dir=reports_dir, moment=moment, tz_name=tz_name)
- Following prune_reports(reports_dir, policy, now=moment) and state.prune(moment) calls remain unchanged
- Patch succeeded; lint status was ok with no output

## Concepts
- Python patching
- report generation
- report retention
- dry_run guard

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/runner.py`

_Importance: 4 · Confidence: 1_
