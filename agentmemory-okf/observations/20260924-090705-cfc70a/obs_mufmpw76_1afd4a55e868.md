---
type: FileRead
title: AGENTS.md for tui_gateway/ui-tui subsystem
description: Architecture docs for TUI and JSON-RPC backend serving three consumers
resource: agentmemory://observation/obs_mufmpw76_1afd4a55e868
tags: ["JSON-RPC backend", "contract generation", "server→client requests", "TUI architecture", "multi-consumer gateway", "fileread"]
timestamp: 2026-09-24T14:30:32.512312+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 6
confidence: 1
---
# Summary

Read the AGENTS.md documenting the TUI gateway architecture. It describes a three-consumer JSON-RPC backend (TUI, Desktop, dashboard) with a declared-in-Python/generated-for-TypeScript contract system, peer-to-peer transport, and strict process separation where TypeScript renders and Python owns agent logic.

## Facts
- File: ~/.hermes/hermes-agent/tui_gateway/AGENTS.md
- TUI activated via `hermes --tui` or `HERMES_TUI=1`; fully replaces classic prompt_toolkit CLI
- tui_gateway backend shared by TUI, Desktop app, and dashboard /chat (three consumers)
- Process model: Node (Ink) renderer ↔ stdio JSON-RPC ↔ Python (tui_gateway) running AIAgent + tools + sessions
- TypeScript owns screen; Python owns sessions, tools, model calls, slash-command logic; never move agent behaviour into renderer
- Transport: newline-delimited JSON-RPC over stdio, peer-to-peer; server→client requests (approval, clarify, sudo, secret, vault.*, connection, desktop read/act bridges) and event notifications
- Facade: tui_gateway/server.py; methods in methods_*.py siblings; events in event_publisher.py/event_replay.py; server→client requests in server_requests.py
- send() blocks agent thread until matching srq- id response; cancel* withdraws with request.cancel; open_requests(sid) replayed on session.resume/session.events.since
- Client declares capabilities {server_requests: true} on gateway.ready; WebSocket clients lacking this fail fast instead of stalling agent
- Contracts declared in Python (tui_gateway/contracts/) and generated for TS; register_method refuses undeclared names; dispatcher rejects unknown param keys (4000 + path)
- HERMES_TEST_ISOLATION=1 raises ContractViolation on result/payload mismatch; production only logs
- Generated artifacts: apps/shared/src/gateway-contract.generated.ts and gateway-contract.openrpc.json via scripts/gen_gateway_contracts.py; tests/tui_gateway/contracts/test_generated.py guards staleness
- Wire changes require Pydantic model → regenerate → tsc propagates to consumers

## Concepts
- JSON-RPC backend
- contract generation
- server→client requests
- TUI architecture
- multi-consumer gateway

## Files
- `~/.hermes/hermes-agent/tui_gateway/AGENTS.md`

_Importance: 6 · Confidence: 1_
