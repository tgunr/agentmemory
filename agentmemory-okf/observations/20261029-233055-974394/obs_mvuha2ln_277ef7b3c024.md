---
type: CommandRun
title: Regenerated gateway contracts and ran contract tests
description: Codegen + pytest on tests/tui_gateway/contracts succeeded; repo has pending session-profile-move changes
resource: agentmemory://observation/obs_mvuha2ln_277ef7b3c024
tags: ["gateway contracts", "codegen", "OpenRPC schema", "pytest", "session profile move", "RPC methods", "commandrun"]
timestamp: 2026-10-30T04:34:31.206798+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

Regenerated the gateway contract artifacts (TypeScript types and OpenRPC spec) from source and verified the contract test suite passes. The working tree shows in-progress work on session profile moves spanning the gateway sessions contract definitions, RPC methods module, and a new dedicated test file.

## Facts
- Ran scripts/gen_gateway_contracts.py, which wrote apps/shared/src/gateway-contract.generated.ts and apps/shared/src/gateway-contract.openrpc.json
- pytest tests/tui_gateway/contracts passed: 4 passed in 0.92s
- git status shows modified: apps/shared/src/gateway-contract.generated.ts, apps/shared/src/gateway-contract.openrpc.json, tui_gateway/contracts/sessions.py, tui_gateway/methods_session.py
- Untracked new test file: tests/tui_gateway/test_session_profile_move.py
- Command executed from /Users/davec/.hermes/hermes-agent using .venv/bin/python; exit_code 0

## Concepts
- gateway contracts
- codegen
- OpenRPC schema
- pytest
- session profile move
- RPC methods

## Files
- `scripts/gen_gateway_contracts.py`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `tui_gateway/contracts/sessions.py`
- `tui_gateway/methods_session.py`
- `tests/tui_gateway/test_session_profile_move.py`
- `tests/tui_gateway/contracts`

_Importance: 5 · Confidence: 1_
