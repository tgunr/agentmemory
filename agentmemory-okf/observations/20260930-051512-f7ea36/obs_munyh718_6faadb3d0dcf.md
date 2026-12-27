---
type: FileRead
title: Read tui_gateway changes reference doc
description: tui_gateway payloads + TUI status-bar segments guide
resource: agentmemory://observation/obs_munyh718_6faadb3d0dcf
tags: ["tui_gateway", "JSON-RPC", "OpenModel", "contract generation", "status bar segments", "width tier gating", "tail budget", "server-side gating", "fileread"]
timestamp: 2026-09-30T10:21:51.450136+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 6
confidence: 1
---
# Summary

Reference document describing the end-to-end workflow for adding payload fields to tui_gateway and status-bar segments to the TUI. Covers the Python model declaration, server population with server-side gating, TS contract regeneration, staleness gate, width-tier gating, config gating, tail-budget rendering order, type narrowing, build/test commands, and a pattern for unit-testing server helpers without importing the heavy server module.

## Facts
- tui_gateway is the JSON-RPC backend for THREE consumers: TUI (Ink over stdio), Desktop app, and dashboard /chat
- Usage and similar wire models are OpenModel, producer-owned: add optional fields in Python and regenerate — consumers tolerate unknown extras
- Adding a payload field: 1) declare on model in tui_gateway/contracts/common.py (e.g. Usage) with optional + _url companion; 2) populate in tui_gateway/server.py::_get_usage wrapped in contextlib.suppress(Exception), attach NOTHING when data source doesn't apply (server-side gating)
- Step 3: regenerate TS contracts via scripts/gen_gateway_contracts.py rewriting apps/shared/src/gateway-contract.generated.ts (+ openrpc); flows into TUI via apps/shared/src/gateway-events.ts (export *)
- Step 4: staleness gate pytest tests/tui_gateway/contracts/test_generated.py
- Status-bar segment pattern in ui-tui/src/components/appChrome.tsx: statusBarSegments(cols) gates by width tier — tps 110, latency 104, cacheHit 96, subagents 92, bg 88, voice 84, compressions 80, duration 76, bar 72
- Every segment gated by ok('field_name') shared display.status_bar.fields config (null = all on); register new name in config surface
- Tail budget: showX = segs.x && ok('x') && !!text && fits(SEP + stringWidth(text)), render {showX ? <Text ...>{' │ '}{text}</Text> : null}; fits() consumes budget — position in sequence IS drop priority on narrow terminals
- Generated payload fields are T | null | undefined — narrow before use: typeof usage.provider_usage === 'string'
- Build/test: cd ui-tui && npm run typecheck then npx vitest run src/__tests__/appChromeStatusRule*.test.tsx; npm run build prebuilds dist/entry.js, launcher rebuilds automatically on next start when sources newer; running TUI keeps old python + bundle until restarted
- tui_gateway/server.py imports whole agent stack (slow, side-effectful) — do not import for pure-helper unit test; instead read file, regex-extract helper source span, exec in namespace preloaded with narrow imports (json, pathlib, …); keep real integration coverage in contract/staleness tests

## Concepts
- tui_gateway
- JSON-RPC
- OpenModel
- contract generation
- status bar segments
- width tier gating
- tail budget
- server-side gating

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-ui/references/tui-gateway-changes.md`
- `tui_gateway/contracts/common.py`
- `tui_gateway/server.py`
- `scripts/gen_gateway_contracts.py`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-events.ts`
- `tests/tui_gateway/contracts/test_generated.py`
- `ui-tui/src/components/appChrome.tsx`

_Importance: 6 · Confidence: 1_
