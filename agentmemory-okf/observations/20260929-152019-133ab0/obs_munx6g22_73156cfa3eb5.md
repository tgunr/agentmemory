---
type: CommandRun
title: Git comparison shows tg/main ahead by one commit
description: hermes-agent repo, fetched from remote tg
resource: agentmemory://observation/obs_munx6g22_73156cfa3eb5
tags: ["git fetch", "branch divergence", "commit comparison", "hermes-agent", "commandrun"]
timestamp: 2026-09-30T09:45:30.312313+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Ran git fetch tg and compared main against tg/main in the hermes-agent repository. tg/main contains exactly one commit (8630981230) that main lacks, dated Aug 22 2026, which substitutes $1/$@ args in slash command dispatch across cli.py, gateway/run.py, and tui_gateway/methods_tools.py. A broader tree diff against main's 09e6f93390 shows extensive changes across 13637 files, indicating significant divergence beyond that single commit.

## Facts
- git fetch tg succeeded
- tg/main is at 8630981230, dated 2026-08-22 10:25:00 -0500
- Commit message: fix(quick_commands): substitute $1/$@ args in slash command dispatch
- rev-list --left-right --count main...tg/main shows 20651 on main side, 1 on tg/main side
- The unique tg/main commit modifies cli.py (+27), gateway/run.py (+21), tui_gateway/methods_tools.py (+26/-1): 73 insertions, 1 deletion
- Diff of Aug22 commit tree vs main's 09e6f93390 spans 13637 files including website assets and tsconfig.json

## Concepts
- git fetch
- branch divergence
- commit comparison
- hermes-agent

## Files
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
