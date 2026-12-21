---
type: FileRead
title: Read GPU price monitor shell script
description: /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh
resource: agentmemory://observation/obs_mvzdz64x_ba7f24ff88e7
tags: ["shell scripting", "web scraping", "price monitoring", "retry logic with backoff", "rate limiting", "Craigslist parsing", "GPU price tracking", "fileread"]
timestamp: 2026-11-02T15:00:54.606277+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 4
confidence: 1
---
# Summary

Read the GPU price monitor shell script which scrapes multiple vendor sites for GPU pricing. The script implements retry logic with backoff, careful rate-limit detection, HTML text extraction, and delegates Craigslist parsing to a separate Python file. It tracks specific GPU models across GPUDojo, SecondHandSilicon, TheComparator, and Craigslist.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh
- Script is GPU price monitor v3 with robust retries and live Craigslist listings
- Sources: GPUDojo, SecondHandSilicon, TheComparator, Craigslist (parsed listings), eBay (links only)
- Usage: gpu_price_monitor.sh [city], city defaults to chicago
- fetch_retry() retries up to 3x with backoff, detects rate-limits via HTTP status + phrases (avoids grepping bare "429" since it appears in price floats and eBay IDs)
- extract_text() strips HTML via python3 regex on stdin
- Craigslist parsing delegated to separate gpu_cl_parse.py to avoid shell/python quote escaping
- Tracked cards include rtx-3090, rtx-4090, rtx-4080-super, tesla-p40, a4000 (slugs vary by site)
- Output was truncated at line 84 within TheComparator section

## Concepts
- shell scripting
- web scraping
- price monitoring
- retry logic with backoff
- rate limiting
- Craigslist parsing
- GPU price tracking

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_
