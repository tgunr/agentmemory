---
type: CommandRun
title: Opportunity scanner demo two collect runs verified incremental dedup
description: Ran two collection passes against demo config with persisted state
resource: agentmemory://observation/obs_mxw2gjua_8dbe2cfe41db
tags: ["opportunity scanner", "RSS collection", "HTML scraping", "incremental deduplication", "state persistence", "commandrun"]
timestamp: 2026-12-20T16:34:36.274734+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

The demo collection ran successfully twice with persisted state. The second run correctly skipped previously seen items, adding only new items while recording source errors for the unreachable endpoint.

## Facts
- First collect run exited 0 and wrote 4 items to /home/davec/.hermes/cache/scratch/opportunity-demo/items.jsonl
- Second collect run exited 0 and wrote 2 additional items, bringing items.jsonl to 6 lines
- HN RSS source returned HTTP 200 with 20 found; first run kept 3 and second run kept 2 with 3 duplicates
- HTML example source returned HTTP 200 with 1 found; first run kept 1 and second run kept 0 with 1 duplicate
- Unreachable source failed with connection refused to http://127.0.0.1:9/nope on both runs
- Persisted state contains 6 seen items; source last item counts are HN RSS 2, HTML example 0, and unreachable 0 with an error flag
- Warnings included HN max_items cap of 3 reached and no article-like links found on the example page

## Concepts
- opportunity scanner
- RSS collection
- HTML scraping
- incremental deduplication
- state persistence

## Files
- `/home/davec/.hermes/cache/scratch/opportunity-demo/config.yaml`
- `/home/davec/.hermes/cache/scratch/opportunity-demo/state.json`
- `/home/davec/.hermes/cache/scratch/opportunity-demo/items.jsonl`

_Importance: 5 · Confidence: 1_
