---
type: FileRead
title: Read GPU Price Monitor Script
description: Inspecting the shell script implementation for GPU price tracking
resource: agentmemory://observation/obs_mvmgv7qf_d38c9fcf381f
tags: ["web scraping", "bash scripting", "exponential backoff", "regex parsing", "rate limiting", "fileread"]
timestamp: 2026-10-24T14:00:48.603575+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 4
confidence: 1
---
# Summary

The user read the content of the GPU price monitor bash script. The script aggregates pricing data from multiple web sources using curl and regex, implementing retry logic and specific parsing rules for each site to avoid common pitfalls like false-positive rate limit detections.

## Facts
- Script name: gpu_price_monitor.sh
- Sources tracked: GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay
- Includes a robust retry mechanism in `fetch_retry` to handle rate limits (429) and captchas
- Uses `python3` for HTML text extraction and regex-based parsing
- Craigslist scraping is handled by a separate helper script: gpu_cl_parse.py
- Uses specific URL slugs for different providers (e.g., SecondHandSilicon requires specific nomenclature)

## Concepts
- web scraping
- bash scripting
- exponential backoff
- regex parsing
- rate limiting

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_
