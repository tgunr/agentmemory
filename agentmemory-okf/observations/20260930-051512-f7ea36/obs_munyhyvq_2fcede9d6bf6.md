---
type: Search
title: Inspect appChrome.tsx usage patterns
description: Analyzing token and resource usage reporting in UI components
resource: agentmemory://observation/obs_munyhyvq_2fcede9d6bf6
tags: ["TUI component architecture", "Token usage monitoring", "React component patterns", "usage metrics", "search"]
timestamp: 2026-09-30T10:22:27.539628+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

The user inspected the implementation details of `appChrome.tsx` to understand how provider usage and token metrics are consumed and rendered in the TUI. This helps identify the shape of the `usage` data structure used throughout the UI.

## Facts
- The `usage` object contains fields: `context_percent`, `context_estimated`, `context_max`, `context_used`, `total`, `compressions`, `dev_credits_spent_micros`, `cache_hit_pct`, `avg_latency_s`, `avg_tps`, and `active_subagents`.
- `appChrome.tsx` implements UI elements like `SpawnHud`, `FloatBox`, and `StickyPromptTracker`.
- Usage metrics are displayed using specific visual cues (e.g., '◎' for cache hits, '◷' for latency, '↑' for TPS).

## Concepts
- TUI component architecture
- Token usage monitoring
- React component patterns
- usage metrics

## Files
- `ui-tui/src/components/appChrome.tsx`

_Importance: 3 · Confidence: 1_
