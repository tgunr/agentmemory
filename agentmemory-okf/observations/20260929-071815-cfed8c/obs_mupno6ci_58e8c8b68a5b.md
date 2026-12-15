---
type: discovery
title: Skill Discovery: blocked-page-recovery
description: Details of the protocol for bypassing 403/429, paywalls, and WAFs
resource: agentmemory://observation/obs_mupno6ci_58e8c8b68a5b
tags: ["web scraping fallback", "WAF bypass", "Wayback Machine API", "archive.today domain rotation", "provenance discipline", "bot detection avoidance", "discovery"]
timestamp: 2026-10-01T14:54:53.728219+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 5
confidence: 1
---
# Summary

The agent identified the 'blocked-page-recovery' skill, which defines a structured workflow for retrieving content when direct web fetching fails due to bot detection, paywalls, or WAFs. This includes specific API usage patterns and strict requirements for citing the provenance of recovered data.

## Facts
- Provides a fallback ladder for failed fetches: Wayback Machine, archive.today, Jina Reader, API-first pivot, and real browser.
- Mandates provenance discipline: citing snapshots with dates vs. live re-renders.
- Wayback Machine API usage: use 'available' API for discovery and CDX for enumeration.
- archive.today requires domain rotation (archive.ph, .md, .li, .is) due to aggressive rate limiting.
- Jina Reader (r.jina.ai) requires a JINA_API_KEY and handles JS-heavy SPAs.
- A bundled script exists at 'scripts/recover_page.py' for automated recovery.

## Concepts
- web scraping fallback
- WAF bypass
- Wayback Machine API
- archive.today domain rotation
- provenance discipline
- bot detection avoidance

## Files
- `scripts/recover_page.py`

_Importance: 5 · Confidence: 1_
