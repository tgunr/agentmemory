---
type: Observation
title: Skill viewed: blocked-page-recovery
description: Tool: skill_view, name: blocked-page-recovery
resource: agentmemory://observation/obs_mupnyvlv_7f254512e377
tags: ["blocked-page-recovery", "Wayback Machine", "paywall bypass", "WAF fallback", "provenance discipline", "observation"]
timestamp: 2026-10-01T15:03:13.025648+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

The agent viewed the blocked-page-recovery skill definition via skill_view. The skill defines an ordered ladder of fallback strategies for fetching pages blocked by 403/429, paywalls, WAFs, or bot detection, starting with the Wayback Machine and ending with a real browser. It emphasizes provenance discipline when citing recovered content and references a bundled recover_page.py script that tries each route in order and validates responses.

## Facts
- Skill name: blocked-page-recovery
- Description: Use when a fetch fails: 403/429, paywall, WAF, bot wall
- Tags: Research, Archives, Wayback, Paywall, WAF, Fallback
- Related skill: grounded-citations
- Version 1.0.0, author Hermes Agent, license MIT, platforms linux/macos/windows
- Recovery ladder: Wayback Machine, archive.today, Jina Reader (requires JINA_API_KEY), API-first pivot, Real browser
- Bundled script: python3 scripts/recover_page.py <url> --json
- Provenance discipline required: cite snapshot dates for Wayback/archive.today as archived, never present as live

## Concepts
- blocked-page-recovery
- Wayback Machine
- paywall bypass
- WAF fallback
- provenance discipline

## Files
- `scripts/recover_page.py`

_Importance: 4 · Confidence: 1_
