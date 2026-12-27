---
type: CommandRun
title: Inspected Reddit scanner collection and result model
description: Read lines 640-710, 714-760, and 865-935 of reddit/opportunity_scanner/reddit.py
resource: agentmemory://observation/obs_mxw2q1i5_26855ebff054
tags: ["Python dataclass", "JSONL output", "Reddit API collection", "deduplication state", "dry-run mode", "error aggregation", "commandrun"]
timestamp: 2026-12-20T16:41:59.069963+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 2
confidence: 1
---
# Summary

The agent inspected the Reddit opportunity scanner implementation to understand collection result tracking and output behavior. The code shows a structured CollectResult model, JSONL appending, default paths, and a non-throwing collect_source with dry-run support.

## Facts
- Read workspace file reddit/opportunity_scanner/reddit.py via sed ranges 640-710, 714-760, and 865-935 in /home/davec/.hermes/kanban/workspaces/t_8742a3cd.
- Defined helper _as_float(value, default) that converts to float or returns default on TypeError/ValueError.
- CollectResult is a dataclass tracking source_id, subreddit, fetched, matched, duplicates, new, written, deferred, invalid, filtered_time, filtered_keyword, skipped, dry_run, and errors.
- CollectResult.status returns "skipped" when skipped, "partial" when errors exist but fetched or written is nonzero, "error" when errors with no fetched/written, otherwise "ok".
- CollectResult.as_dict serializes counts, status, dry_run, and errors for reporting.
- default_paths(config) returns items.jsonl and state.json under <output_dir>/reddit/.
- _append_jsonl creates parent directories and appends one JSON object per item with ensure_ascii=False and sort_keys=True, then flushes.
- collect_source(config, source, *, state=None, state_path=None, output_path=None, dry_run=False, since_hours=DEFAULT_SINCE_HOURS, kinds=("posts","comments"), client=None, now=None, sleep=time.sleep, logger=None) collects one Reddit source.
- collect_source never raises for Reddit/HTTP failures; errors are stored in result.errors. Disabled sources are skipped without a request; dry_run fetches and filters but writes neither JSONL nor state.

## Concepts
- Python dataclass
- JSONL output
- Reddit API collection
- deduplication state
- dry-run mode
- error aggregation

## Files
- `reddit/opportunity_scanner/reddit.py`

_Importance: 2 · Confidence: 1_
