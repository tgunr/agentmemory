---
type: FileRead
title: README/docs for opportunity_scanner Reddit collector
description: Documents stdlib-only Reddit collector behavior, CLI, state, and dedupe
resource: agentmemory://observation/obs_mxw29gye_73e7541bab61
tags: ["Reddit collector", "stdlib-only HTTP", "dedupe state", "atomic state write", "JSONL append", "keyword filtering", "fileread"]
timestamp: 2026-12-20T16:29:05.942606+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 5
confidence: 1
---
# Summary

Documentation describes the Reddit collector's end-to-end pipeline: fetch public JSON listings, filter by time window and keywords, normalize to a fixed schema, dedupe by fullname in atomic state, and append only new items to JSONL. It specifies CLI usage, exit codes, state format, and operational constraints like single-writer state and corrupt-state handling.

## Facts
- Module path: opportunity_scanner/reddit.py; stdlib only, no PRAW/OAuth; uses Reddit public JSON listings with descriptive User-Agent
- CLI flags: --config, --dry-run, --source, --since-hours, --kinds (posts|comments|posts,comments), --output, --state, --json
- Exit codes: 0 all sources fine/skipped, 1 at least one source failed, 2 bad config/arguments
- Fetches https://www.reddit.com/r/<sub>/new.json (posts) and /r/<sub>/comments.json (comments), limit=100, raw_json=1; URL-only sources fetched as-is with .json appended if missing
- Filter order: drop items older than time window, then exclude_keywords (wins), then include_keywords case-insensitive substring on title+text; empty include keeps all
- Normalized item keys exactly: source_id, source_type, url, title, text, author, created_utc, fetched_at; source_type always "reddit"; comment title = parent post title; text = selftext/body; [deleted]/[removed] dropped
- Dedupe keyed by Reddit fullname (reddit:t3_abc); recorded in state before write; JSONL appended only for new items
- Time window from --since-hours or $OPPORTUNITY_WINDOW_HOURS; default 24h, 0 disables; dedupe_window_days from config controls retention
- Defaults: <output_dir>/reddit/items.jsonl (appended), <output_dir>/reddit/state.json (dedupe + per-source last run)
- State rewritten atomically (temp file + os.replace) after each source; entries not seen for dedupe_window_days pruned on load; single-writer; corrupt state is hard error
- Disabled sources reported as skipped and never requested

## Concepts
- Reddit collector
- stdlib-only HTTP
- dedupe state
- atomic state write
- JSONL append
- keyword filtering

## Files
- `opportunity_scanner/reddit.py`

_Importance: 5 · Confidence: 1_
