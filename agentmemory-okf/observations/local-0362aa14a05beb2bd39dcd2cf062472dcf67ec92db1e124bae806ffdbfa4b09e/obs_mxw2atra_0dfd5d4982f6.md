---
type: task
title: Reddit collector implemented for Opportunity Scanner
description: Post-tool-call hook showing completed Reddit data collection module
resource: agentmemory://observation/obs_mxw2atra_0dfd5d4982f6
tags: ["Reddit collector", "JSONL dedupe state", "exponential backoff", "offline testing", "コレクター実装", "task"]
timestamp: 2026-12-20T16:30:09.190452+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 7
confidence: 1
---
# Summary

The Reddit collector module was implemented and verified for the Opportunity Scanner project. It collects posts and comments from Reddit JSON listings, normalizes them to an 8-field contract, writes JSONL output with atomic dedupe state to prevent duplicates on rerun, and handles rate-limit retries with per-source failure isolation. 66 tests pass, including 27 new offline tests, and a demo confirmed dry-run safety, real-run writes, no-duplicate reruns, disabled-source skipping, and isolated 403 failures.

## Facts
- Implemented opportunity_scanner/reddit.py: reads enabled reddit sources, fetches posts/comments from Reddit JSON listings with configured User-Agent, applies time window + include/exclude keyword filters
- Normalizes to 8-field item contract: source_id, source_type, url, title, text, author, created_utc, fetched_at
- Appends new items to JSONL with atomic JSON dedupe state; keys are Reddit fullnames (reddit:t3_x, reddit:t1_y); reruns cannot duplicate
- Retries 429/5xx/408 with exponential backoff honouring Retry-After and X-Ratelimit-Reset; 4xx not retried; per-source isolation; state records last_error
- Test result: OK (66 tests; 39 config + 27 reddit); verification demo via /tmp/reddit_demo.py against local http.server fixture
- Live Reddit blocked from host: HTTP 403 block page from pve.local's IP; needs residential connection or OAuth for live testing
- CLI: python -m opportunity_scanner.reddit --config config.yaml [--source ID]... [--since-hours N] [--kinds posts,comments] [--dry-run] [--output PATH] [--state PATH] [--json]
- Default time window 24h from --since-hours / $OPPORTUNITY_WINDOW_HOURS; config.py unchanged from sibling workspace t_5539956c
- Changed files: opportunity_scanner/reddit.py, tests/test_reddit.py, docs/REDDIT.md, README.md, dist/opportunity-scanner-reddit-collector-0.1.0.tar.gz

## Concepts
- Reddit collector
- JSONL dedupe state
- exponential backoff
- offline testing
- コレクター実装

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/opportunity_scanner/reddit.py`
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/tests/test_reddit.py`
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/docs/REDDIT.md`
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c/dist/opportunity-scanner-reddit-collector-0.1.0.tar.gz`

_Importance: 7 · Confidence: 1_
