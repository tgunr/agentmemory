---
type: discovery
title: Skill Discovery: blocked-page-recovery
description: Documentation for recovering content from blocked or paywalled URLs
resource: agentmemory://observation/obs_mudyhop0_7c6c084588db
tags: ["web scraping fallback", "paywall bypass", "WAF evasion", "provenance discipline", "Wayback Machine API", "archive.today domain rotation", "Jina Reader", "discovery"]
timestamp: 2026-09-23T10:24:32.576764+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The agent discovered the 'blocked-page-recovery' skill, which outlines a structured methodology for retrieving web content when standard fetches fail. This is critical for handling paywalls and bot protection while maintaining citation integrity through provenance tracking.

## Facts
- The skill provides a multi-step "ladder" to bypass 403/429 errors, paywalls, WAFs, and bot detection.
- Recovery ladder: 1. Wayback Machine (archive.org), 2. archive.today (domain rotation), 3. Jina Reader (requires JINA_API_KEY), 4. API-first pivot, 5. Real browser.
- Requires strict provenance discipline: distinguish between 'snapshot' (archived) and 'live' (server-side render or live fetch) when citing.
- A bundled script `scripts/recover_page.py` is available to automate this process.
- archive.today requires domain rotation (archive.ph, .md, .li, .is) due to aggressive rate-limiting.

## Concepts
- web scraping fallback
- paywall bypass
- WAF evasion
- provenance discipline
- Wayback Machine API
- archive.today domain rotation
- Jina Reader

## Files
- `scripts/recover_page.py`

_Importance: 5 · Confidence: 1_
