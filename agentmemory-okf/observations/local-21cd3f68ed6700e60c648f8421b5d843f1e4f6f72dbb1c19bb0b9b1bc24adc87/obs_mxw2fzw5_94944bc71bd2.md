---
type: CommandRun
title: Opportunity scanner dry-run collected 4 items with one source failure
description: Ran with --dry-run --no-delay --timeout 15 from the kanban workspace
resource: agentmemory://observation/obs_mxw2fzw5_94944bc71bd2
tags: ["opportunity scanner", "RSS collection", "HTML scraping", "dry run", "partial failure", "network error", "commandrun"]
timestamp: 2026-12-20T16:34:10.421658+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 4
confidence: 1
---
# Summary

The scanner successfully collected four candidate items from two working sources while one configured source was unreachable. The dry-run completed with exit code 0 despite the partial source failure, and no state or items were persisted.

## Facts
- Command: python3 -m opportunity_scanner collect --config /home/davec/.hermes/cache/scratch/opportunity-demo/config.yaml --dry-run --no-delay --timeout 15
- Exit code 0; tool duration 9672 ms
- 1 of 3 sources failed; others were unaffected
- web-hn-rss (rss): HTTP 200, 20 found, 3 kept, 15 filtered, 0 duplicate, 4.69s; max_items cap 3 reached
- web-example-html (html): HTTP 200, 1 found, 1 kept, 0 filtered, 0 duplicate, 0.06s; no article-like links, page treated as one article
- web-unreachable (-): 0 found, 0 kept, 0 filtered, 0 duplicate, 4.50s; network error for http://127.0.0.1:9/nope: Connection refused
- 4 items listed: Show HN cancellation links/refund scripts; Show HN browser for rabbit holes; Can Archives Remain Open in the Age of AI?; Example Domain
- Dry run wrote no state or items

## Concepts
- opportunity scanner
- RSS collection
- HTML scraping
- dry run
- partial failure
- network error

## Files
- `/home/davec/.hermes/cache/scratch/opportunity-demo/config.yaml`

_Importance: 4 · Confidence: 1_
