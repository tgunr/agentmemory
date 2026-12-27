---
type: FileRead
title: Daily runner documentation for opportunity_scanner
description: README section covering scheduling, CLI flags, output layout, reports, and dedupe
resource: agentmemory://observation/obs_mxw332qg_4e0c243eceda
tags: ["opportunity scanner", "daily runner", "CLI scheduling", "report generation", "dedupe", "fileread"]
timestamp: 2026-12-20T16:52:07.192505+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

Read a documentation file describing the daily runner for the opportunity_scanner CLI. It covers the full scan pipeline (collect, dedupe, classify, report, prune), all command-line flags and their meanings, the output directory structure, report contents, and the two-layer persistent deduplication mechanism. Content was truncated during the dedupe section.

## Facts
- Command: `python -m opportunity_scanner run --once` runs one full scan and exits (scheduling mode)
- CLI flags include --config/-c, --once, --offline, --dry-run, --limit, --threshold, --output-dir, --since-hours, --no-classify, --retention-days, --keep-min-runs, --json, --quiet
- Exit codes: 0 success (partial source failures included), 1 all sources failed or crash, 2 bad config/arguments
- Output layout: items.jsonl, leads.jsonl, reports/ (md+json+csv + latest.*), state/ (run-state.json, reddit-state.json, web-state.json)
- Dedupe is two-layer: collector state keyed by canonical URL/fullname, and run-state.json remembering item URLs and reported leads
- Retention: prune reports/state older than N days (default 90 via OPPORTUNITY_RETENTION_DAYS), always keep newest N report groups (default 7)
- Report includes run summary, leads ranked by score, sources table, errors/warnings

## Concepts
- opportunity scanner
- daily runner
- CLI scheduling
- report generation
- dedupe

## Files
- `README.md`

_Importance: 4 · Confidence: 1_
