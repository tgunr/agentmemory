---
type: file_edit
title: Patched provider-catalogs skill: Kilo per-session collector architecture
description: Updated references/kilo-usage-api.md and skill triggers for Kilo usage meter recipe
resource: agentmemory://observation/obs_mtyf0tw0_d59e5cb36975
tags: ["per-session collector architecture", "Kilo usage API", "focused session resolution", "balance endpoint", "menu bar meter", "file_edit"]
timestamp: 2026-09-12T13:23:00.811498+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 7
confidence: 1
---
# Summary

The provider-catalogs skill was patched to document the Kilo per-session collector architecture. The key correction: usage meters must follow the active session's provider/model, not the global default (model.default), which routinely differs. The focused session is found via open leases in active_sessions.json combined with the newest last_activity_at in state.db. Free tiers skip the balance API entirely. Current deployment details for the Kilo menu bar meter (collector script, Swift display app, LaunchAgent) were also recorded.

## Facts
- Patched references/kilo-usage-api.md in skill provider-catalogs: replaced global model.default guidance with per-session resolution (focused session via leases + last_activity_at)
- Free tiers (kilo-auto/free, kilo-auto/small): skip balance call, report token counts from state.db sessions/session_model_usage
- Paid tiers (frontier, balanced, efficient): hit Kilo trpc balance endpoint
- Focused session resolution: open leases from ~/.hermes/runtime/active_sessions.json → newest last_activity_at in state.db sessions; fallback to newest non-cron session
- Dead ends documented: desktop localStorage tombstoned, LevelDB compacts mid-read, DevToolsActivePort stale
- Current deployment: collector ~/.hermes/scripts/kilo_usage.py (cron every 5m, no_agent), display KiloUsageBar native Swift NSStatusItem, LaunchAgent com.davec.kilousagebar.plist
- Balance math: totalBalance_mUsd / 1e6 → USD; Kilo Pass = currentPeriodUsageUsd vs base+bonus allowance
- Patched skill trigger description to include building live usage/balance meters/dashboards
- Patched bettertouchtool skill (third operation)
- 3 operations applied, all successful

## Concepts
- per-session collector architecture
- Kilo usage API
- focused session resolution
- balance endpoint
- menu bar meter

## Files
- `references/kilo-usage-api.md`

_Importance: 7 · Confidence: 1_
