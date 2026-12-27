---
type: Search
title: Hermes cron storage locations identified
description: Searched ~/.hermes JSON files for snapshot and mail keywords
resource: agentmemory://observation/obs_mtoipsrx_5257e60c6e25
tags: ["cron storage", "Hermes sessions", "JSON file search", "curator backups", "search"]
timestamp: 2026-09-05T15:08:42.844572+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal search was run to locate where cron-related storage data lives in the Hermes system. The grep across JSON files revealed multiple storage locations: session request dumps in ~/.hermes/sessions/, webui session files, and dated cron-jobs.json backups in ~/.hermes/skills/.curator_backups/. This helps map where scheduled task data and agent memory snapshots are persisted.

## Facts
- Command searched ~/.hermes for JSON files containing provider_snapshot, model_snapshot, Important-mail, Workday start, or agentmemory-okf
- Found request_dump JSON session files under /Users/davec/.hermes/sessions/
- Found cron-jobs.json backup files under /Users/davec/.hermes/skills/.curator_backups/ with timestamps 2026-08-21, 2026-08-28, and 2026-09-04
- Also found webui session JSON files under /Users/davec/.hermes/webui/sessions/
- Exit code was 0, indicating successful search

## Concepts
- cron storage
- Hermes sessions
- JSON file search
- curator backups

## Files
- `/Users/davec/.hermes/sessions/request_dump_20260722_091508_5ddc4a_20260722_092106_348631.json`
- `/Users/davec/.hermes/sessions/request_dump_20260825_122540_dae1d0_20260825_122710_146698.json`
- `/Users/davec/.hermes/sessions/request_dump_20260825_005157_4d6f79_20260825_105040_875086.json`
- `/Users/davec/.hermes/sessions/request_dump_20260825_005157_4d6f79_20260825_104029_696881.json`
- `/Users/davec/.hermes/sessions/request_dump_20260722_091508_5ddc4a_20260722_092248_138482.json`
- `/Users/davec/.hermes/webui/sessions/20260803_122902_f4daff.json`
- `/Users/davec/.hermes/webui/sessions/20260805_055554_5fae0e.json`
- `/Users/davec/.hermes/skills/.curator_backups/2026-09-04T14-11-46Z/cron-jobs.json`
- `/Users/davec/.hermes/skills/.curator_backups/2026-08-28T13-47-19Z/cron-jobs.json`
- `/Users/davec/.hermes/skills/.curator_backups/2026-08-21T13-19-51Z/cron-jobs.json`

_Importance: 5 · Confidence: 1_
