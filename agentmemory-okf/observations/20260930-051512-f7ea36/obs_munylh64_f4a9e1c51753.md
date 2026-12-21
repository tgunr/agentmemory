---
type: file_edit
title: Add Kilo provider usage feed to TUI gateway usage reporting
description: Patch in tui_gateway/server.py exposes Kilo usage data only for kilocode sessions.
resource: agentmemory://observation/obs_munylh64_f4a9e1c51753
tags: ["Python usage reporting", "provider-specific telemetry", "Kilo usage meter", "JSON status feed", "exception suppression", "TUI gateway", "file_edit"]
timestamp: 2026-09-30T10:25:11.210151+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 6
confidence: 1
---
# Summary

The edit adds a provider-specific usage readout to the TUI gateway server, surfacing Kilo collector status only for kilocode sessions. It is deliberately exception-safe so malformed or unavailable usage feeds cannot disrupt normal usage reporting. This improves client visibility into Kilo usage without changing behavior for other providers.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/tui_gateway/server.py to extend the usage dictionary with Kilo provider usage information.
- The new block runs after the existing HERMES_DEV_CREDITS credit-spent handling and returns the updated usage dict.
- It is gated by the session agent provider: after stripping and lowercasing, the provider must equal "kilocode"; other providers receive no provider_usage key.
- It reads JSON from Path(get_hermes_home()) / "scripts" / "kilo_usage_status.json", a collector feed written by the kilo_usage.py cron.
- If feed display is non-empty, it sets usage["provider_usage"] to the stripped display value and, when feed url exists, sets usage["provider_usage_url"].
- The feed read and parsing are wrapped in contextlib.suppress(Exception) so a status readout cannot break usage reporting.
- Patch reported success and lint status ok with no output.

## Concepts
- Python usage reporting
- provider-specific telemetry
- Kilo usage meter
- JSON status feed
- exception suppression
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 6 · Confidence: 1_
