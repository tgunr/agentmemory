---
type: CommandRun
title: Inspected two 2026-12-20 report summaries from opp-demo pipeline
description: Ran a Python one-liner in /home/davec/.hermes/cache/scratch/opp-demo-out to print summaries and item URLs from reports/2026-*.json
resource: agentmemory://observation/obs_mxw37iew_df4bee44bd7e
tags: ["opportunity pipeline", "web item fetching and classification", "lead extraction", "source health checks / dead endpoints", "JSON report schema with run_id and summary stats", "commandrun"]
timestamp: 2026-12-20T16:55:34.136621+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 2
confidence: 1
---
# Summary

A terminal command inspected two recent report JSONs from an opportunity-demo pipeline that fetches web items, classifies them, and extracts leads. Both runs fetched 21 items and reported one intentional dead-end source failure; the first produced 1 lead while the second produced none, indicating the pipeline ran successfully but yielded no new opportunity in the second pass.

## Facts
- Run reports/2026-12-20_105446.json: run_id 2026-12-20T105446-2177090, started 16:54:46Z, finished 16:54:55Z, duration 8.266s, 3 sources checked (2 ok, 1 failed, 1 skipped), 21 items fetched, 6 new, 0 duplicates, 6 classified, 1 lead, 0 duplicate leads, 0 classify errors.
- Run reports/2026-12-20_105508.json: run_id 2026-12-20T105508-2178480, started 16:55:08Z, finished 16:55:24Z, duration 16.097s, same source counts (3 checked, 2 ok, 1 failed, 1 skipped), 21 items fetched, 5 new, 0 duplicates, 5 classified, 0 leads, 0 classify errors.
- Both runs recorded identical error: web-dead network error for http://127.0.0.1:9/nothing with Errno 111 Connection refused.
- First run items included UAB Free Energy Brain Theory PDF, Hacker News item 50977627, GitHub hitxueliang/cancel-without-pain, skillfrog.io RLHF/HITL article, GitHub LEXUGE/robotic, and example.com.
- Second run items included a lemmy.ml image URL, an AP article on forever-chemicals investigation, the CCC congress 2026 fahrplan page, Hacker News item 50975131, and publicseminar.org archives-in-the-age-of-ai.

## Concepts
- opportunity pipeline
- web item fetching and classification
- lead extraction
- source health checks / dead endpoints
- JSON report schema with run_id and summary stats

## Files
- `/home/davec/.hermes/cache/scratch/opp-demo-out/reports/2026-12-20_105446.json`
- `/home/davec/.hermes/cache/scratch/opp-demo-out/reports/2026-12-20_105508.json`

_Importance: 2 · Confidence: 1_
