---
type: Search
title: Config file search for consolidation/auto-compress settings
description: Searched /Volumes/AI/agentmemory/src/config.ts for consolidation, interval, and auto-compress env flags; 6 matches found
resource: agentmemory://observation/obs_mrto26y6_6f50890f34cd
tags: ["env var configuration", "consolidation", "auto-compression", "feature flag gating", "Stop-hook recursion", "search"]
timestamp: 2026-07-20T20:17:45.387377+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A grep-style search of the agentmemory config module located the API for toggling consolidation and auto-compression via environment variables. This reveals the feature flags and guard conditions that control background consolidation behavior, which is relevant for understanding or modifying auto-compression settings.

## Facts
- Search was run on /Volumes/AI/agentmemory/src/config.ts with pattern "consolidat|Consolidat|Interval|CONSOLIDATION_INTERVAL|autoCompress|AutoCompress|AUTO_COMPRESS"
- 6 total matches; all in src/config.ts
- Line 133: comment states Agent-SDK fallback is off by default to avoid a Stop-hook recursion loop; opt in with AGENTMEMORY_AUTO_COMPRESS=true + AGENTMEMORY_ALLOW_AGENT_SDK=true
- Line 350: export function isConsolidationEnabled(): boolean
- Line 379: comment notes richer LLM-generated summaries can set AGENTMEMORY_AUTO_COMPRESS=true
- Lines 382-383: export function isAutoCompressEnabled(): boolean returns getMergedEnv()["AGENTMEMORY_AUTO_COMPRESS"] === "true"
- Line 399: export function getConsolidationDecayDays(): number
- No matches for CONSOLIDATION_INTERVAL or autoCompress symbols outside these locations in this file

## Concepts
- env var configuration
- consolidation
- auto-compression
- feature flag gating
- Stop-hook recursion

## Files
- `/Volumes/AI/agentmemory/src/config.ts`

_Importance: 5 · Confidence: 1_
