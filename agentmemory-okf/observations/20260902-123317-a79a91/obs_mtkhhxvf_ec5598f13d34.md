---
type: discovery
title: Loaded blocked-page-recovery skill for fetch failures
description: Skill guidance for 403/429 errors, paywalls, WAFs, and bot walls
resource: agentmemory://observation/obs_mtkhhxvf_ec5598f13d34
tags: ["blocked-page-recovery", "Wayback Machine", "archive.today", "Jina Reader", "API-first pivot", "provenance discipline", "CDX index", "WAF bot detection", "discovery"]
timestamp: 2026-09-02T19:23:31.895060+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 4
confidence: 1
---
# Summary

The agent loaded the blocked-page-recovery skill for situations where a fetch fails with 403/429, paywalls, WAFs, or bot detection. It provides an ordered fallback ladder plus strict provenance rules so recovered pages can be cited correctly. This matters because archived copies may be stale and must not be confused with live content.

## Facts
- The blocked-page-recovery skill v1.0.0 by Hermes Agent, MIT licensed, is for fetch failures such as 403/429, paywalls, Cloudflare bot walls, and WAF blocks; it warns not to loop on the same URL.
- The recovery ladder is Wayback Machine available API first, then archive.today domain rotation, then Jina Reader when JINA_API_KEY is set, then an API-first pivot, then a real browser as the last resort.
- A bundled script at scripts/recover_page.py can run as python3 scripts/recover_page.py "URL" --json; it tries routes in order, validates every body, and prints the first genuine hit with provenance.
- Provenance must be preserved: Wayback and archive.today copies are snapshots and should be cited with a snapshot date such as as archived 2026-08-06, never presented as the live page; Jina Reader and live fetches or browser access are live.
- Wayback discovery uses the archive.org available API for the closest snapshot URL and timestamp; the CDX index enumerates snapshots but can intermittently return 503, so fall back to the available API rather than retry-hammering it.
- Wayback works for publicly crawled URLs but fails for robots-blocked sites, never-crawled URLs, and JS-only SPAs whose snapshots do not render.
- archive.today is useful for paywalled or deleted content but rate-limits aggressively; iterate archive.ph, archive.md, archive.li, and archive.is with a /newest/ URL path and max-time 20, and validate the body rather than trusting HTTP status because 429 can return rate-limit HTML.
- Jina Reader via r.jina.ai requires JINA_API_KEY and uses an Authorization Bearer header to server-side render the live page to markdown; anonymous access returns 401 with Turnstile, so skip the route when the env var is unset.
- After 2-3 blocked attempts on a site, pivot to data endpoints such as /api/, /graphql, .json, or RSS on the same host because WAFs protect the HTML surface more aggressively than data endpoints.
- If the user needs current data like prices, availability, or breaking news, a snapshot is context not an answer and its age must be noted explicitly.

## Concepts
- blocked-page-recovery
- Wayback Machine
- archive.today
- Jina Reader
- API-first pivot
- provenance discipline
- CDX index
- WAF bot detection
- snapshot versus live citation

## Files
- `scripts/recover_page.py`

_Importance: 4 · Confidence: 1_
