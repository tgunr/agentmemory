---
type: CommandRun
title: feat(tui): surface the Kilo usage meter in the status bar
description: Committed in ~/.hermes/hermes-agent on branch main
resource: agentmemory://observation/obs_munyngy8_388ca21cc56c
tags: ["git commit", "TUI status bar segment", "Kilo usage meter", "provider_usage contract field", "commandrun"]
timestamp: 2026-09-30T10:26:44.237872+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 6
confidence: 1
---
# Summary

A git commit was made in ~/.hermes/hermes-agent to re-add the Kilo usage meter segment to the TUI status bar after it was lost in a repo update. The commit touches the usage contract, server logic, CLI defaults, TUI component, generated shared contracts, OpenRPC spec, and tests, totaling 108 insertions across 7 files.

## Facts
- Commit hash f591ff4500 created with 7 files changed, 108 insertions, 1 deletion
- Files added: tui_gateway/contracts/common.py, tui_gateway/server.py, hermes_cli/config_defaults.py, ui-tui/src/components/appChrome.tsx, apps/shared/src/gateway-contract.generated.ts, apps/shared/src/gateway-contract.openrpc.json, tests/tui_gateway/test_tui_gateway_server.py
- Usage contract gains optional provider_usage and provider_usage_url fields (producer-owned)
- _get_usage attaches usage fields only for Kilo sessions, reading from the collector feed under the session's profile home; corrupt/missing feed degrades to omission
- appChrome.tsx gains a providerUsage status-bar segment gated on width>=92, tail-budgeted, accent-colored, and controlled by display.status_bar.fields containing 'provider_usage'

## Concepts
- git commit
- TUI status bar segment
- Kilo usage meter
- provider_usage contract field

## Files
- `tui_gateway/contracts/common.py`
- `tui_gateway/server.py`
- `hermes_cli/config_defaults.py`
- `ui-tui/src/components/appChrome.tsx`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `tests/tui_gateway/test_tui_gateway_server.py`

_Importance: 6 · Confidence: 1_
