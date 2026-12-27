---
type: CommandRun
title: People search scraping blocked by 403 responses
description: Attempted to query TruePeopleSearch and FastPeopleSearch for James West in Conroe, TX
resource: agentmemory://observation/obs_mudtjhvu_c6af9fd06496
tags: ["web scraping", "HTTP 403 Forbidden", "anti-bot protection", "commandrun"]
timestamp: 2026-09-23T08:05:58.982868+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The agent tried to scrape two people-search websites for a person's age using curl with a browser user agent. Both sites responded with HTTP 403 (Forbidden), indicating anti-bot protection blocked the requests, so no age data was extracted from either page.

## Facts
- TruePeopleSearch returned HTTP 403 with 518280 bytes
- FastPeopleSearch returned HTTP 403 with 99714 bytes
- Both greps for age patterns returned no results due to blocked responses
- Requests used a Chrome 126 user agent and ran from /tmp
- Exit code was 0 with no error reported

## Concepts
- web scraping
- HTTP 403 Forbidden
- anti-bot protection

## Files
- `/tmp/tps.html`
- `/tmp/fps.html`

_Importance: 3 · Confidence: 1_
