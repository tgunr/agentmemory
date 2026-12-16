---
type: FileRead
title: Read GPU price monitor script
description: Inspecting the bash script for GPU price scraping logic
resource: agentmemory://observation/obs_mwgj9sqo_b2e0b6ac8e58
tags: ["web scraping", "bash scripting", "exponential backoff", "rate limiting", "regex parsing", "fileread"]
timestamp: 2026-11-14T15:01:13.527660+00:00
source: agentmemory
session_id: local-099c9d8d5297acfe248ed631ddb2d55de5c407686a82946e5c5c244a411b4ff9
importance: 4
confidence: 1
---
# Summary

The user is inspecting a bash-based web scraper designed to monitor GPU prices across multiple platforms. The script implements robust error handling for rate limits and uses Python snippets for text extraction and specialized parsing.

## Facts
- The script `gpu_price_monitor.sh` scrapes GPU prices from GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay.
- Includes a `fetch_retry` function with exponential backoff and specific rate-limit detection (avoiding false positives on "429" inside price floats).
- Uses a Python helper `extract_text` for stripping HTML tags and whitespace.
- Craigslist scraping relies on a static HTML shell and a separate parser `gpu_cl_parse.py`.
- Contains specific URL slug mapping requirements for different providers (e.g., GPUDojo and SecondHandSilicon).

## Concepts
- web scraping
- bash scripting
- exponential backoff
- rate limiting
- regex parsing

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_
