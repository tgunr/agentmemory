---
type: discovery
title: View synthesizes set_at_utc; app.py does not restamp it
description: Investigating tag state resolution precedence and timestamp handling
resource: agentmemory://observation/obs_muraihff_ee0c65256367
tags: ["tag state resolution", "precedence contract", "set_at_utc synthesis", "discovery"]
timestamp: 2026-10-02T18:22:05.496654+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The investigation confirms the view layer (tags.py) is responsible for synthesizing set_at_utc timestamps, while app.py does not restamp them. The precedence contract for tag state resolution lives in docs/CLASSIFICATION.md and CATEGORY_TAXONOMY.md, establishing strongest-first ordering between confirmed and override states.

## Facts
- tags.py synthesizes set_at_utc in three locations (lines 528, 549, 574) using set_at_utc or _utc_now_iso()
- app.py contains no references to set_at_utc (no restamping)
- Precedence contract documented in docs/CLASSIFICATION.md and CATEGORY_TAXONOMY.md
- Delete endpoint writes {"axis", "key", "set_at_utc"} records (line 582)

## Concepts
- tag state resolution
- precedence contract
- set_at_utc synthesis

## Files
- `imgtagplus/tags.py`
- `imgtagplus/app.py`
- `docs/CLASSIFICATION.md`
- `CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
