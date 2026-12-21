---
type: file_write
title: opportunity_scanner.reddit module written
description: Reddit source collector for daily opportunity scanner
resource: agentmemory://observation/obs_mxw23vai_e4fc23cb0af0
tags: ["Reddit API", "Python stdlib urllib", "JSONL output", "dedupe state", "exponential backoff", "opportunity scanner", "file_write"]
timestamp: 2026-12-20T16:24:44.586911+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 6
confidence: 1
---
# Summary

A new Reddit source collector module was written for the opportunity scanner project. It reads enabled Reddit sources from a validated config, fetches posts/comments through Reddit's public JSON endpoints using only stdlib urllib, applies time/keyword filters, normalizes items to a shared contract, appends results to JSONL, and maintains dedupe state. It includes retry logic with exponential backoff for 429/5xx responses and isolates source failures so one bad source doesn't halt the whole run.

## Facts
- Module path: opportunity_scanner/reddit.py
- Uses stdlib only (urllib), no PRAW or OAuth
- Fetches subreddit recent posts and comments via Reddit public JSON listings
- Filters items by time window and include/exclude keywords
- Normalizes survivors to contract: source_id, source_type, url, title, text, author, created_utc, fetched_at
- Appends to JSONL file and records dedupe entry in JSON state file
- Retries 429/5xx with exponential backoff, honoring Retry-After and X-Ratelimit-* headers
- Descriptive User-Agent from config.user_agent is mandatory
- One failing source does not stop other sources
- Error classes: FetchError, StateError
- Constants: DEFAULT_SINCE_HOURS=24.0, LISTING_LIMIT=100, STATE_VERSION=1
- CLI: python -m opportunity_scanner.reddit --config config.yaml --dry-run
- Library API: load_config, collect_all, summarize
- Task ID: 9273a8a5-96c7-40d8-b696-41a70bc0fc68

## Concepts
- Reddit API
- Python stdlib urllib
- JSONL output
- dedupe state
- exponential backoff
- opportunity scanner

## Files
- `opportunity_scanner/reddit.py`

_Importance: 6 · Confidence: 1_
