---
type: file_edit
title: Patch finish summary timing in opportunity scanner runner
description: Updated runner.py finish-summary block to account for elapsed duration before setting finished_utc.
resource: agentmemory://observation/obs_mxw37wir_87e468c2fabb
tags: ["finish summary timing", "UTC timestamp calculation", "Python script patch", "file_edit"]
timestamp: 2026-12-20T16:55:52.419676+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

The agent edited the finish-summary logic in the opportunity scanner runner so the completion timestamp reflects the elapsed run duration when a reference moment is available. This improves consistency between duration_seconds and finished_utc. The patch passed lint.

## Facts
- Patched /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/runner.py near line 892.
- Moved summary.duration_seconds assignment before summary.finished_utc so finished_utc can include elapsed time.
- When now is not None, finished_utc uses moment plus summary.duration_seconds; otherwise it uses _utc_now().
- Patch applied successfully and lint status was ok.

## Concepts
- finish summary timing
- UTC timestamp calculation
- Python script patch

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/opportunity_scanner/runner.py`

_Importance: 5 · Confidence: 1_
