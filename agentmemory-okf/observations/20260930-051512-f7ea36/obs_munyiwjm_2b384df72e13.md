---
type: Search
title: Search for cache_hit references
description: Scanning codebase for cache hit implementation details
resource: agentmemory://observation/obs_munyiwjm_2b384df72e13
tags: ["cache hit rate", "TUI implementation", "configuration caching", "forensics logging", "search"]
timestamp: 2026-09-30T10:23:11.168084+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

The user performed a grep search across the codebase to identify how 'cache_hit' is utilized. This reveals usage in the TUI for display, in the CLI for configuration caching, and in forensics for performance tracking.

## Facts
- Usage of 'cache_hit' spans UI components (appChrome.tsx), types (gatewayTypes.ts), forensics (logcalls.py), and CLI config/status bar (config.py, cli_status_bar_mixin.py).
- UI displays cache hit percentage (cache_hit_pct) with specific color thresholds (>=70% and >=40%).
- CLI implements a custom caching mechanism with functions like _raw_config_cache_hit and _load_config_cache_hit.
- Forensics logs track 'cache_hit_ratio_overall'.

## Concepts
- cache hit rate
- TUI implementation
- configuration caching
- forensics logging

## Files
- `ui-tui/src/components/appChrome.tsx`
- `ui-tui/src/gatewayTypes.ts`
- `evals/postmortem/forensics/logcalls.py`
- `hermes_cli/config.py`
- `hermes_cli/cli_status_bar_mixin.py`

_Importance: 4 · Confidence: 1_
