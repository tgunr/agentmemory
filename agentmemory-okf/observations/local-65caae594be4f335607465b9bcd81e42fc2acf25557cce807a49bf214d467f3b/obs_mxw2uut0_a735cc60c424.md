---
type: FileRead
title: Daily orchestration module run_daily for opportunity_scanner
description: Python source implementing collect -> classify -> dated report pipeline
resource: agentmemory://observation/obs_mxw2uut0_a735cc60c424
tags: ["daily orchestration pipeline", "dependency injection", "report generation Markdown JSON CSV", "data retention pruning", "item deduplication", "fileread"]
timestamp: 2026-12-20T16:45:43.668217+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

The observation captured the source code of the daily orchestration module for the opportunity_scanner package. It implements a complete daily pipeline that collects items from Reddit and web/RSS sources, classifies them into leads, deduplicates against prior runs, writes dated reports in multiple formats, and applies retention pruning. The module is designed for offline testing via dependency injection.

## Facts
- Module defines run_daily() executing the full daily job: load config, run enabled collectors (Reddit + web/RSS) with per-source error isolation, drop already-seen items, classify new items into scored leads, drop already-reported leads, write dated Markdown/JSON/CSV reports under output_dir/reports, and prune old reports/state per retention policy.
- CLI entry point is python -m opportunity_scanner run --once, implemented by run_main().
- Components are dependency-injectable so the entire flow can be tested offline.
- Constants: STATE_VERSION=1, REPORT_VERSION=1, DEFAULT_RETENTION_DAYS=90, DEFAULT_KEEP_MIN_RUNS=7.
- Report output formats: Markdown, JSON, CSV.
- Uses relative imports from sibling modules: classifier, config, items, model_client, reddit, state, web.

## Concepts
- daily orchestration pipeline
- dependency injection
- report generation Markdown JSON CSV
- data retention pruning
- item deduplication

## Files
- `opportunity_scanner/daily.py`

_Importance: 5 · Confidence: 1_
