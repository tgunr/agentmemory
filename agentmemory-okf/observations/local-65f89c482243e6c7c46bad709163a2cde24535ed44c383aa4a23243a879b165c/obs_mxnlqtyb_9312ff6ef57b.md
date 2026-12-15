---
type: FileRead
title: Read GPU Price Monitor Script
description: Inspecting shell script for GPU price scraping logic
resource: agentmemory://observation/obs_mxnlqtyb_9312ff6ef57b
tags: ["web scraping", "exponential backoff", "rate limiting", "bash scripting", "regex parsing", "fileread"]
timestamp: 2026-12-14T18:24:33.059800+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 4
confidence: 1
---
# Summary

The user read the contents of a bash script designed to monitor GPU prices across various web platforms. The script contains robust error handling, specific URL slug requirements for different vendors, and custom parsing logic for Craigslist.

## Facts
- Script path: /Users/davec/.hermes/_retired/ollama-20261214_003800/scripts/gpu_price_monitor.sh
- Uses curl with custom User-Agent and retry logic with exponential backoff.
- Implements rate-limit detection by checking HTTP status and specific phrases (e.g., "too many requests") rather than just "429" to avoid false positives in price floats.
- Parses multiple sources: GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay.
- Uses a helper Python script (gpu_cl_parse.py) for Craigslist parsing to handle complex HTML/quoting.
- Uses an inline Python snippet for HTML text extraction (stripping scripts/styles).

## Concepts
- web scraping
- exponential backoff
- rate limiting
- bash scripting
- regex parsing

## Files
- `/Users/davec/.hermes/_retired/ollama-20261214_003800/scripts/gpu_price_monitor.sh`

_Importance: 4 · Confidence: 1_
