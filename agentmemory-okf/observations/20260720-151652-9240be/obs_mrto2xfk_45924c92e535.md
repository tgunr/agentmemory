---
type: Search
title: Search for consolidationIntervalMs usage
description: Found 3 matches in src/index.ts
resource: agentmemory://observation/obs_mrto2xfk_45924c92e535
tags: ["auto-consolidation scheduling", "environment variable configuration", "search"]
timestamp: 2026-07-20T20:18:19.709278+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

Searched the codebase for consolidationIntervalMs to locate where the auto-consolidation interval is configured. It is read from the CONSOLIDATION_INTERVAL_MS environment variable with a 2-hour default and used to schedule recurring consolidation, with the interval logged at boot.

## Facts
- File: /Volumes/AI/agentmemory/src/index.ts, lines 539, 589, 591
- Line 539: consolidationIntervalMs parsed from process.env.CONSOLIDATION_INTERVAL_MS with default "7200000" (2 hours)
- Line 589: value used as interval for scheduling auto-consolidation
- Line 591: logged via bootLog as "Auto-consolidation: enabled (every ${consolidationIntervalMs / 60000}m)"

## Concepts
- auto-consolidation scheduling
- environment variable configuration

## Files
- `/Volumes/AI/agentmemory/src/index.ts`

_Importance: 3 · Confidence: 1_
