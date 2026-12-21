---
type: Search
title: Search for CSS container queries in desktop app src
description: Found 10 matches across 5 files in apps/desktop/src
resource: agentmemory://observation/obs_muo7uaqj_2ba504f5050a
tags: ["CSS container queries", "container-type inline-size", "@container rule", "Tailwind @container utility", "responsive layout", "search"]
timestamp: 2026-09-30T14:43:59.319853+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A search for CSS container query syntax in the desktop app source returned 10 matches across 5 files, hitting the result limit. Container queries are declared in the global stylesheet via container-type: inline-size and an @container rule, while the billing settings UI opts into them using Tailwind-style "@container" wrapper divs. This suggests the billing surfaces use container-query-based responsive layouts rather than viewport media queries.

## Facts
- Search pattern: @container|container-name|container-type, path: /Users/davec/.hermes/hermes-agent/apps/desktop/src, limit 10, output_mode content
- total_count returned 10 (limit reached, possible truncation)
- styles.css lines 1855 and 1877 declare "container-type: inline-size;", line 1897 has "@container (inline-size > 0) {"
- Tailwind-style "@container" class used in billing components: current-plan-card.tsx:20, plans-view.tsx:210, auto-reload-row.tsx:170, index.tsx:356, 449, 532, 565
- index.tsx matches at 449 and 532 also carry "mb-6" utility class
- No matches for "container-name" appeared in the results

## Concepts
- CSS container queries
- container-type inline-size
- @container rule
- Tailwind @container utility
- responsive layout

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/styles.css`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/billing/current-plan-card.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/billing/plans-view.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/billing/auto-reload-row.tsx`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/billing/index.tsx`

_Importance: 2 · Confidence: 1_
