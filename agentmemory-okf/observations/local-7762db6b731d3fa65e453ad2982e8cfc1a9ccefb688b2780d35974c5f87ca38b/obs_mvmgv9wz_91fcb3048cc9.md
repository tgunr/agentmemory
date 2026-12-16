---
type: FileRead
title: Read Craigslist Parser Script
description: /Users/davec/.hermes/profiles/ollama/scripts/gpu_cl_parse.py
resource: agentmemory://observation/obs_mvmgv9wz_91fcb3048cc9
tags: ["regex parsing", "web scraping", "static HTML parsing", "Craigslist scraping", "fileread"]
timestamp: 2026-10-24T14:00:51.438631+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 3
confidence: 1
---
# Summary

The script is a helper for a shell-based GPU price monitor. It parses the static HTML shell of Craigslist to avoid JavaScript dependency and handle quote-escaping issues more robustly than a shell script.

## Facts
- Python script used to parse Craigslist static search results via regex.
- Uses regex patterns for LI, A, TITLE, PRICE, and LOC elements.
- Includes a NOISE_RE filter to exclude ads (e.g., "we buy", "wanted").
- Reads raw HTML from stdin and outputs formatted strings.

## Concepts
- regex parsing
- web scraping
- static HTML parsing
- Craigslist scraping

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_cl_parse.py`

_Importance: 3 · Confidence: 1_
