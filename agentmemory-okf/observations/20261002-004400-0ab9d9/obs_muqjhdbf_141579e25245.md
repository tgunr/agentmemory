---
type: FileRead
title: Read AGENTS.md gateway documentation lines 115-139
description: Read file /Users/davec/.hermes/hermes-agent/gateway/AGENTS.md with limit 25 offset 115
resource: agentmemory://observation/obs_muqjhdbf_141579e25245
tags: ["Gateway lifecycle", "Session identity resolution", "Profile scope", "gateway/session_identity.py::resolve_identity", "AGENTS.md documentation", "fileread"]
timestamp: 2026-10-02T05:45:23.880338+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read lines 115-139 of the gateway AGENTS.md documentation file, covering the gateway lifecycle versus the Desktop app and the profile scope for session identity resolution. The content explains that the control plane (hermes serve) dies with the app while the messaging gateway survives via detached spawning, and that identity is canonicalized once per event using resolve_identity in gateway/session_identity.py. The file is truncated and continues at offset 140.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/AGENTS.md
- Total lines: 255, file size: 20646 bytes, truncated: true
- Lines read: 115-139 of 255; hint suggests offset=140 to continue
- Gateway lifecycle: hermes serve (control plane, desktop-spawned child) dies with the app; gateway run (messaging gateway) survives the app
- Gateway spawned detached via _spawn_hermes_action with start_new_session / DETACHED_PROCESS so before-quit SIGTERM never reaches it
- Windows shim-unlock teardown (taskkill /T /F on venv-shim holders, issue #85265) replaced by pause-for-update (#92091)
- Gateways stamp code_sha/code_version into gateway_state.json (status.py) for updater fleet verification
- Profile scope: one identity per inbound event, canonicalized first via gateway/session_identity.py::resolve_identity
- resolve_identity answers which bot received it, who may admit it, where it runs; pins frozen RoutingIdentity on source

## Concepts
- Gateway lifecycle
- Session identity resolution
- Profile scope
- gateway/session_identity.py::resolve_identity
- AGENTS.md documentation

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/AGENTS.md`

_Importance: 5 · Confidence: 1_
