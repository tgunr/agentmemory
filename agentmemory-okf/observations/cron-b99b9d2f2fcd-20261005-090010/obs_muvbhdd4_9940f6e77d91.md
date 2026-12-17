---
type: FileRead
title: Read GPU Price Monitor Script
description: Inspecting a Bash script for GPU pricing scraping
resource: agentmemory://observation/obs_muvbhdd4_9940f6e77d91
tags: ["bash scripting", "web scraping", "exponential backoff", "regex parsing", "rate limiting", "fileread"]
timestamp: 2026-10-05T14:00:17.894227+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 3
confidence: 1
---
# Summary

The user read a Bash script designed to monitor GPU prices across multiple websites. The script uses curl for fetching and Python for parsing, featuring robust error handling for rate limiting.

## Facts
- Script path: /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh
- Sources: GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay
- Implements retry logic with exponential backoff for 429 rate limits
- Uses Python subprocesses for regex-based HTML parsing and text extraction
- Supports city-based Craigslist searches via command line argument

## Concepts
- bash scripting
- web scraping
- exponential backoff
- regex parsing
- rate limiting

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
