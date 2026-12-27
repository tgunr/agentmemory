---
type: Search
title: Searched Skills Hub for web scraping, design, and ecommerce skills
description: Ran a terminal loop of `hermes skills search` across 5 queries; results truncated after web design
resource: agentmemory://observation/obs_mxkw9ish_f4beb14c312c
tags: ["Skills Hub search", "hermes skills search", "web scraping", "web design CSS patterns", "Chrome WebMCP", "scrapling stealth browsing", "search"]
timestamp: 2026-12-12T20:55:42.689873+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

The agent queried the Skills Hub to discover available skills for web scraping, web design, and related tasks. Results surfaced a mix of official and community skills, with scrapling standing out for stealth scraping and Cloudflare bypass. The output was cut off after the web design results, so the remaining three queries' findings are unknown.

## Facts
- Command looped over queries: "web scraping", "web design", "image generation", "product catalog", "ecommerce", invoking `hermes skills search "$q"` with output piped to head -25; tool ran in ~11144ms with status ok
- For "web scraping": 25 results found, including scrapling (source official, trust official) for stealth browsing and Cloudflare bypass, afrexai-web-scraping-engine (clawhub, community), web-scraping-tool-selection-strategy (Chinese description), and spider (Chrome + WebMCP primary method)
- For "web design": 13 results found, including Web Design (CSS implementation patterns for layout, typography, color, spacing) and timeflow-web-design-guidelines (UI code review compliance), plus web-design-lead-qualifier
- Output was truncated before displaying results for image generation, product catalog, and ecommerce queries

## Concepts
- Skills Hub search
- hermes skills search
- web scraping
- web design CSS patterns
- Chrome WebMCP
- scrapling stealth browsing

_Importance: 4 · Confidence: 1_
