---
type: CommandRun
title: Provider usage feed added to TUI gateway and contract
description: Git diff inspection of UI component, generated gateway contract, and TUI gateway server
resource: agentmemory://observation/obs_muf7ygx7_b2fa803cb955
tags: ["provider usage meter", "cron collector", "TUI gateway", "generated TypeScript contract", "JSON feed caching", "silent error handling", "commandrun"]
timestamp: 2026-09-24T07:37:18.375715+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

The diff shows a provider-usage readout being wired into the TUI gateway and shared gateway contract. A cron collector writes a JSON feed with a compact paid-provider balance display, and the gateway caches it before attaching it only when provider or model identifiers match. Missing or unreadable feeds are intentionally silent so the status display cannot break usage reporting.

## Facts
- The command diffed ui-tui/src/components/appChrome.tsx, apps/shared/src/gateway-contract.generated.ts, and tui_gateway/server.py; visible output showed contract and server changes before truncation.
- apps/shared/src/gateway-contract.generated.ts adds optional provider_usage and provider_usage_url string fields to the Usage and SessionUsageResult interfaces.
- tui_gateway/server.py adds a module-level _PROVIDER_USAGE_FEED cache containing path, mtime, and data.
- New _provider_usage_fields(model, provider) reads <hermes home>/scripts/kilo_usage_status.json, caches it by path and mtime, and maps feed display to provider_usage and feed url to provider_usage_url when present.
- Matching logic lowercases session provider and model prefix and compares them with the feed provider/model; mismatches return an empty dict, with model-prefix fallback when session provider is absent.
- _get_usage merges these fields under contextlib.suppress(Exception), so a missing or unreadable feed never breaks usage reporting.
- The feed is written by scripts/kilo_usage.py, a registered no_agent cron with zero LLM tokens, polling a paid provider balance API; an example display is "Kilo · $36.39 left · Pass $113.51/$68.60".
- The feature is intended as a status-bar provider balance readout for paid providers, while free or local-model sessions attach nothing because tokens are already shown.

## Concepts
- provider usage meter
- cron collector
- TUI gateway
- generated TypeScript contract
- JSON feed caching
- silent error handling

## Files
- `ui-tui/src/components/appChrome.tsx`
- `apps/shared/src/gateway-contract.generated.ts`
- `tui_gateway/server.py`

_Importance: 6 · Confidence: 1_
