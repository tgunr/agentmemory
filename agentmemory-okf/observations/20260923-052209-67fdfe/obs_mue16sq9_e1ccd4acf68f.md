---
type: discovery
title: Blocked page recovery skill definition
description: skill_view for blocked-page-recovery
resource: agentmemory://observation/obs_mue16sq9_e1ccd4acf68f
tags: ["blocked-page-recovery", "web scraping fallback", "Wayback Machine", "archive.today", "Jina Reader", "provenance", "discovery"]
timestamp: 2026-09-23T11:40:03.439103+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 4
confidence: 1
---
# Summary

The agent retrieved the blocked-page-recovery skill definition via skill_view. The skill documents a cheapest-first ladder of fallback routes for blocked fetches (403/429, paywall, WAF, bot wall), a bundled recovery script, and mandatory provenance rules for citing recovered copies.

## Facts
- Skill name: blocked-page-recovery
- Description: Use when a fetch fails: 403/429, paywall, WAF, bot wall
- Tags: Research, Archives, Wayback, Paywall, WAF, Fallback
- Related skill: grounded-citations
- Version 1.0.0, author Hermes Agent, MIT license, platforms linux/macos/windows
- Recovery ladder: Wayback Machine, archive.today, Jina Reader (needs JINA_API_KEY), API-first pivot, real browser
- Bundled script: python3 scripts/recover_page.py "<URL>" --json
- Provenance must be preserved per route: snapshot for archives, live for Jina/browser

## Concepts
- blocked-page-recovery
- web scraping fallback
- Wayback Machine
- archive.today
- Jina Reader
- provenance

## Files
- `scripts/recover_page.py`

_Importance: 4 · Confidence: 1_
